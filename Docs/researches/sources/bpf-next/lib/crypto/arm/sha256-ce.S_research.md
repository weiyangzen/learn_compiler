# Research: sources/bpf-next/lib/crypto/arm/sha256-ce.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha256-ce.S`
- Purpose: SHA-224/256 transform using ARMv8 Crypto Extensions on arm32.
- Important symbols: `add_only`/`add_update` macros combine `sha256su0`, `sha256su1`, `sha256h`, and `sha256h2`; `.Lsha256_rcon` stores all 64 SHA-256 constants.
- Dependencies/config: requires ARMv8 crypto/NEON ISA; byte-swaps inputs on little-endian builds.
- Integration role: CE fast path called by `sha256.h` when `have_ce` is enabled.
- Risks: assumes the state layout matches `struct sha256_block_state` exactly and keeps all rounds entirely in vector registers, so ABI/register mistakes are catastrophic.
- Study notes: unlike SHA-1 CE, the constants are streamed from a table rather than built with immediates.
