# Research: sources/bpf-next/lib/crypto/arm64/sha1-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha1-ce-core.S`
- Purpose: arm64 SHA-1 transform using ARMv8 SHA1 instructions.
- Important symbols: `add_only`, `add_update`, `loadrc`; exported `sha1_ce_transform`.
- Dependencies/config: requires `.arch armv8-a+crypto`; constants are built with `movz/movk` instead of read from memory.
- Integration role: sole arm64 accelerated SHA-1 backend used by `sha1.h`.
- Risks: uses alternating “ev/od” macro variants to ping-pong temporary vectors and scalar lanes; this is compact but easy to mis-trace.
- Study notes: relative to the arm32 CE file, this version is cleaner because it can use AArch64 register width and direct crypto mnemonics.
