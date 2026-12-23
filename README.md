# Blockchain Mining Simulator

A learning-focused web simulator that lets you **interact with Proof-of-Work mining step by step**.
Change the nonce, raise the difficulty, start auto mining, and watch miners race to extend a chain.

**Live demo:** [blockchain.ronny.dev](https://blockchain.ronny.dev)

![Blockchain Mining Simulator overview](docs/screenshots/overview.png)

## What You Can Learn

- **Hashes are unpredictable.** Every nonce produces a completely different hash, so the only way to find a valid one is to keep trying.
- **Difficulty controls rarity.** A valid hash must start with as many `0`s as the difficulty. Each extra zero makes a match 16 times rarer.
- **Miners compete for rewards.** The first miner to find a valid hash wins the block and its reward, and more hashrate means more chances per second.
- **Blocks are linked.** Each new block stores the previous block's hash, which is how a chain forms.

## Features

| Feature | Description |
| --- | --- |
| Block header | Shows the previous hash, a sample transaction ID and the nonce that are hashed together. |
| Manual nonce | Type a nonce, press `Increment` to try the next value, or `Randomize` to jump to a random one. |
| Difficulty slider | Sets the target from 1 to 5 leading zeros and shows the expected number of tries (16^difficulty). |
| Auto mining | Tries nonces automatically every 200 ms until you stop it. |
| Competition mode | Adds three rival miners (Atlas Pool 15 H/s, Nova Rig 20 H/s, Lumen Solo 10 H/s) next to you (10 H/s). |
| Rewards | The winning miner earns 6.25 per block. Totals are shown per miner and for the whole network. |
| Blockchain view | Shows the latest 10 blocks with their hash, previous hash and the miner who found them. |
| Live status and event log | Tracks the last winner, current block height and total hash tries, and logs mining events. |
| Guided tour | A short in-app walkthrough of what to try first. |

## Screenshots

### Competition mode with a growing chain

Four miners race for each block. The winner is highlighted, the chain grows below the puzzle, and every event is logged.

![Competition mode with mined blocks](docs/screenshots/competition-mode.png)

### Guided tour

![Guided tour overlay](docs/screenshots/guided-tour.png)

## How to Use

1. Press `Guided Tour` for a quick overview, or start right away.
2. Change the nonce with the input, `Increment` or `Randomize`, and watch the hash output change.
3. Keep trying until the hash starts with the target zeros. The status turns to `Solved!` and a block is added.
4. Move the `Difficulty` slider to see how much harder each extra zero makes the puzzle.
5. Press `Auto Mine` to let the simulator try nonces for you.
6. Turn on `Competition Mode` to race against other miners.
7. Press `Reset Simulation` to start a new chain at the current difficulty.

## Run Locally

The project is plain HTML, CSS and JavaScript with no build step or dependencies.

```bash
git clone https://github.com/wookingwoo/blockchain-simulator.git
cd blockchain-simulator
```

Then open `index.html` in your browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Project Structure

```text
.
├── index.html          # UI layout
├── styles.css          # Styles and animations
├── app.js              # Simulation logic and interactions
└── docs/screenshots/   # Images used in this README
```

## How It Works

- The block header is `previousHash | transactions | nonce`.
- The header is hashed with a small, fast non-cryptographic hash that produces a 32-character hex string, so the simulation stays responsive in the browser.
- A hash is valid when it starts with `difficulty` zeros. With 16 possible hex characters, the expected number of tries is `16^difficulty`.
- When a miner finds a valid hash, the block is added to the chain, the miner earns the reward, and a new block with fresh transactions begins.

## Educational Notice

This simulator simplifies cryptography for learning purposes. It does not use real Bitcoin hashing (SHA-256),
does not connect to any network, and is not related to real cryptocurrency mining.
