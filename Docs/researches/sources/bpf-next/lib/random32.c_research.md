# Research: sources/bpf-next/lib/random32.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/random32.c`
- Purpose: kernel pseudo-random generator implementation using the combined Tausworthe `lfsr113` algorithm, plus seeding and optional self-tests.
- Important symbols: `prandom_u32_state()`, `prandom_bytes_state()`, `prandom_seed_full_state()`, internal `prandom_warmup()`, and `CONFIG_RANDOM32_SELFTEST` test vectors.
- Dependencies: uses `struct rnd_state`, per-CPU state helpers, `get_random_bytes()`, `put_unaligned()`, `cond_resched()`, and initcall/selftest infrastructure.
- Integration role: provides fast deterministic pseudo-randomness APIs distinct from cryptographic RNGs.
- Risks: explicitly non-cryptographic; seeding must satisfy lower-bound constraints on `s1..s4`, enforced via `__seed`. Decoder-like selftest loops can be long but are gated by config.
- Study notes: `prandom_bytes_state()` fills full 32-bit chunks first, then spills leftover bytes from one more generated word; selftests verify boundary seeds and long-run sequence values against GSL.
