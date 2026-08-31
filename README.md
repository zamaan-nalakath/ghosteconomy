# Ghost Economy

ZK-verified private proof-of-income for the gig economy on [Midnight Network](https://midnight.network). Workers prove income stability against a floor without revealing dollar amounts, platforms, or individual transactions.

**Live dApp (Preview):** [https://ghosteconomy.vercel.app](https://ghosteconomy.vercel.app)  
**Live demo video:** [Watch on YouTube](https://youtu.be/8SXWbeyvi98)

| Level | Codename | Status |
|-------|----------|--------|
| L1 | New Moon | Complete |
| L2 | Waxing Crescent | Complete |
| **L3** | **First Quarter** | **Complete** |

## Screenshots

### Landing (desktop)

![Landing desktop](docs/screenshots/frontend-landing-desktop.png)

### Badge registry (desktop)

![Registry desktop](docs/screenshots/frontend-app-desktop.png)

### Landing (mobile)

![Landing mobile](docs/screenshots/frontend-landing-mobile.png)

## Preview deployment

| Field | Value |
|-------|--------|
| Network | `preview` |
| Frontend | [ghosteconomy.vercel.app](https://ghosteconomy.vercel.app) |
| Demo video | [YouTube](https://youtu.be/8SXWbeyvi98) |
| Contract address | `55de4ffd42d3e55924c40a46d55a3e69074a1282f2a0a8d072fec29e699bc0ec` |
| Indexer | `https://indexer.preview.midnight.network/api/v4/graphql` |
| ZK assets | `/zk/ghost-economy` |

Config source: [`web/src/config.ts`](web/src/config.ts). Connect **Lace** or **1AM** on **preview**.

## Test output (4 tests passing)

```text
fahmin@Defiance15:~/midnight/ghosteconomy$ yarn test:local
yarn run v1.22.22
$ MIDNIGHT_NETWORK=undeployed yarn test
$ NODE_OPTIONS='--experimental-vm-modules' vitest run

 RUN  v3.2.4 /home/fahmin/midnight/ghosteconomy

 ✓ src/test/ghost-economy.test.ts (4)
   ✓ Ghost Economy Contract (4)
     ✓ deploys the contract
     ✓ registers income profile with disclosed commitments only
     ✓ rejects duplicate profile registration
     ✓ rejects insufficient income consistency

 Test Files  1 passed (1)
      Tests  4 passed (4)
   Start at  03:13:08
   Duration  52.64s

Done in 53.41s.
```

Full dump: [`docs/screenshots/test-passing.txt`](docs/screenshots/test-passing.txt).

CI/CD: [`.github/workflows/ci.yml`](.github/workflows/ci.yml) — compile + local stack + `yarn test:local` on every push and pull request.

## Privacy claim

| Data | Visibility | Where |
|------|------------|-------|
| `workerSecret` | **Private** | Witness + local private state |
| Monthly income vector (12 months) | **Private** | Witness only |
| `profileCommitment` | **Public** | `profiles` map key |
| `workerCommitment` | **Public** | `ProfileEntry.workerCommitment` |
| `incomeTier` (0–3) | **Public** | Coarse Bronze / Silver / Gold |
| `consistencyMonths` | **Public** | Consecutive months above floor |

**What an observer learns:** a worker registered at a disclosed floor with a tier badge and consistency count. They cannot recover monthly dollars, platforms, or transactions from chain data alone.

## Circuits

| Circuit | Purpose |
|---------|---------|
| `registerIncomeProfile(minMonthlyCents, requiredMonths)` | Prove incomes ≥ floor; disclose tier + consistency |
| `workerCommitment` / `profileCommitment` | Pure commitment helpers |

Tier buckets: Bronze ≥ 3 months, Silver ≥ 6, Gold ≥ 12.

## Quick start

```bash
nvm use 22
yarn install
yarn compile
yarn env:up
yarn test:local
yarn sync:zk
yarn web:dev          # http://127.0.0.1:5173
```

| Script | Purpose |
|--------|---------|
| `yarn test:local` | Integration tests on undeployed |
| `yarn deploy:preview` | Deploy contract to preview |
| `yarn web:build` | Production Vite build (`web/` → Vercel root) |
| `yarn sync:zk` | Copy managed ZK assets into `web/public` |

## Project structure

```
contracts/   Compact + managed ZK artifacts
api/         Shared contract helpers
src/         Wallet, deploy, vitest
web/         React 19 + Vite dApp (Vercel root directory)
```

## Toolchain

| Component | Version |
|-----------|---------|
| Node.js | 22+ |
| Compact | 0.31.1 |
| compact-runtime | 0.16.0 |
| compact-js | 2.5.1 |
| midnight-js | 4.1.1 |
| ledger-v8 | 8.1.0 |

## License

MIT

## Idea (level-pack section)

ZK-verified private proof-of-income for the gig economy on [Midnight Network](https://midnight.network). Workers prove income stability against a floor without revealing dollar amounts, platforms, or individual transactions.

**Live dApp (Preview):** [https://ghosteconomy.vercel.app](https://ghosteconomy.vercel.app)  
**Live demo video:** [Watch on YouTube](https://youtu.be/8SXWbeyvi98)

| Level | Codename | Status |
|-------|----------|--------|
| L1 | New Moon | Complete |
| L2 | Waxing Crescent | Complete |
| **L3** | **First Quarter** | **Complete** |

## Setup (level-pack section)

```bash
# 1. install toolchain (compact, docker, node 22, yarn)
# 2. bring up the local midnight stack
node .claude/skills/midnight-level-pack/scripts/midnight-up.mjs --project .
# 3. compile the contract
# 4. deploy
yarn deploy:undeployed
# 5. run the web
yarn web:dev
# 6. audit
node .claude/skills/midnight-level-pack/scripts/midnight-audit.mjs --project . --target-level 3
```

## Privacy Model (level-pack section)

The contract's public ledger carries only what the system needs to make itself auditable: aggregate state, epoch counters, public roots, and any commitment the contract chose to disclose. The private witness and the local private state hold everything else — identity, payloads, sealed bids, individual positions. Selective disclosure via `disclose()` is the boundary between the two.

| observer can see | observer cannot see |
|------------------|---------------------|
| aggregate state, epoch counters, public roots, and the disclosed subset chosen by the contract | identity, payloads, sealed bids, individual positions, witness values, and any local private state |
| whether a proof of solvency / participation / threshold was produced for the current epoch | the contents that fed the proof (only the proof itself is public) |
| a count of fills, votes, registrations, or claims | who participated in any single fill, vote, registration, or claim |
| an aggregate eligibility nullifier root | which member satisfied the membership check |
| the on-chain clearing flag of an auction or liquidation | the bid vector and the winning bid until the contract chooses to disclose them |


## Architecture (level-pack section)

1. **Compact contract** — circuits and ledger.
2. **Node-side API** — providers, wallet, deploy, CLI, tests.
3. **Browser shell** — multi-page app, Lace wallet, debug drawer.

## Links

- Live demo: https://ghosteconomy-midnight.vercel.app _(placeholder)_
- X profile: https://x.com/ghosteconomy-midnight _(placeholder — see docs/x-profile.md)_
- users.md / feedback.md: PLACEHOLDER opt-out per session instructions
