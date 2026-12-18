# AgentEscrow

**AI agents hire freelancers. USDC settles only on proof.**

Most agentic-payment products move money between bots. AgentEscrow is the contract layer they lack: an agent creates a job and invoice, locks USDC in escrow under a hard spending-policy ceiling, a freelancer anywhere in the world submits proof of work, a verifier checks it, and payment releases with a public receipt. Disputes keep funds locked until a human decides.

## Why it is different
- **Human-in-the-loop by design** — agents get autonomy up to a policy cap; anything above needs human approval before escrow funds.
- **Global freelancers first** — a clipper in Lagos, an editor in Manila, a designer in Buenos Aires needs only a wallet. No US bank account, no PayPal (which cannot receive in Nigeria).
- **Proof-of-work release** — public link / GitHub commit / published URL verified before USDC moves.
- **Circle-native architecture** — USDC settlement on **Arc**, **Circle Wallets** for agent and freelancer accounts, **CCTP** so clients fund escrow from any chain, **Nanopayments** for per-clip micro-jobs.

## Demo
Open `index.html` (single file, no build). Create a job → invoice + policy check → lock escrow → submit proof → verify + release → receipt. Settlement is **simulated and labelled as such**; no fake transaction is presented as real. Grant milestones replace the simulator with Arc testnet escrow, then mainnet Circle Wallets + CCTP.

## Roadmap
1. Arc testnet escrow contract + USDC lock/release/refund, public receipts.
2. Circle Wallets (agent + freelancer), CCTP funding from Base/Solana/Ethereum.
3. Verifier agents (link/commit checks), dispute flow, Nanopayments micro-jobs.
4. Pilot: 20 real freelancer jobs (clippers/editors) paid through AgentEscrow.

Built by Tarik Junior (@TJuniorq3dd) — github.com/tarik-tty
