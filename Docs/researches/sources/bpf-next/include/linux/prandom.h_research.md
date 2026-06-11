# Research: sources/bpf-next/include/linux/prandom.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/prandom.h`
Fast pseudorandom state definition and helpers. `struct rnd_state` holds four 32-bit state words; exported routines generate words/bytes or seed per-CPU state, and `prandom_seed_state()` derives minimally valid seeds using `__seed()`. Integration role is lightweight non-cryptographic randomness for kernel internals, layered on `random.h` for full-state seeding. Risk is conceptual: this is explicitly pseudo-random and unsuitable for security-sensitive use.
