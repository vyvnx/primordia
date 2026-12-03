primordia
=========

two species, one finite world, no fitness function.
brains are inherited, never trained. what survives is what worked.

deterministic: same seed + same config = same digest, down to every weight
in every surviving brain.

```
  seed ──▶ world ──▶ epoch ──▶ epoch ──▶ ... ──▶ result + digest
            │          │
         terrain     sense ─▶ brain (8→8→5, tanh) ─▶ act
         climate     eat · rest · move · breed
         resource    birth = recombine(parents) + mutate
```

rust workspace · react + webgl2 · axum websockets · sqlite


how it works
------------

- every organism carries an immutable genome: a body *and* a brain
- genes only change at birth, by recombining both parents and mutating
- the brain decides where to go, whether to chase food, rest or breed
- nothing scores it. surviving and reproducing is the only feedback
- the world is a torus of land and impassable sea; grazed land regrows
  from its edges first, seeded by the neighbours still standing

```
Species A: initial 500, final 2514, change +2014 (+402.8%)
  genes    speed 1.300 -> 1.087   metabolism 1.200 -> 0.240
  behavior food seeking 0.516 -> 0.985   rest tendency 0.492 -> 0.043
  brain drift 0.3798 per neural gene from the founder policy
```


run
---

```sh
cargo run --release
cargo run --release -- --seed 1234 --population-per-species 500 --epochs 500
cargo run --release -- --twins 2 --epochs 300   # same bodies, different founder brains
```

web ui:

```sh
npm run server   # rust ws server on :3001
npm run dev      # vite on :5173
```

the page *is* the world: a fullscreen canvas with terrain, the resource field
depleting and regrowing, and every sampled organism moving in real time.
one server owns the run; every tab joins the same world in progress.


the game
--------

bet **darwin coins** (play money, no value, no cash-out) on how a run ends:

```
  [ species A ]   [ coexistence ]   [ species B ]

  open market 30s ─▶ lock ─▶ run 500 epochs ─▶ settle ─▶ next
```

- pari-mutuel, 5% burned, winners split the pool
- seed is committed as `sha256(... seed || nonce)` before the first bet and
  revealed after lock, so neither the server nor a bettor can peek
- the game crate depends on nothing but `serde`. it cannot reach the
  ecology, and a test fails if it ever does


layout
------

```
crates/
  core        rng, config, hashing, seed derivation
  genetics    genome, mutation, recombination
  world       terrain, climate, resource field
  ecology     organisms, neural policy, behaviour
  simulation  state, EpochEngine, cpu engine
  replay      run digests
  game        coins, markets, settlement
apps/
  cli         the sim binary
  server      axum http + websocket, binary frame protocol
  web         react + webgl2 world view
experiments/  recorded runs, each with its command + digest
```


test
----

```sh
cargo test --workspace
npm test -w @ecosym/web
```

any engine must pass `conformance::verify_engine`: accounting, reproductive
isolation, genome immutability, bounds, and determinism.
