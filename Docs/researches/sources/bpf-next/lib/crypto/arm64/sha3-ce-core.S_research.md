# Research: sources/bpf-next/lib/crypto/arm64/sha3-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha3-ce-core.S`
- Purpose: arm64 SHA-3/Keccak-f transform using ARMv8.2 SHA-3 instructions.
- Important symbols: custom instruction macros `eor3`, `rax1`, `bcax`, `xar`; exported `sha3_ce_transform`; `.Lsha3_rcon` contains 24 Keccak round constants.
- Dependencies/config: requires CPUs with SHA-3 instructions; block size is a runtime parameter expected to be one of a fixed set of absorb rates.
- Integration role: shared backend for SHA3-224/256/384/512 and SHAKE absorb/permutation operations.
- Risks: block-size branching only covers supported rates and assumes callers never pass anything else. The same routine is also reused for bare Keccak-f by feeding zero blocks.
- Study notes: the file explicitly implements the Keccak round steps via SHA-3 extension instructions rather than a conventional scalar lane permutation.
