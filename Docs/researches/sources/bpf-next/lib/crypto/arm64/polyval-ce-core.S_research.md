# Research: sources/bpf-next/lib/crypto/arm64/polyval-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/polyval-ce-core.S`
- Purpose: POLYVAL multiplication and block hashing using ARMv8 PMULL/crypto instructions.
- Important symbols: `karatsuba1`, `karatsuba2`, `montgomery_reduction`, `full_stride`, `partial_stride`; exported `polyval_mul_pmull` and `polyval_blocks_pmull`; `.Lgstar` holds the reduction polynomial helper constant.
- Dependencies/config: requires `.arch armv8-a+crypto`; assumes the key powers array is laid out as `h^8 ... h^1`.
- Integration role: high-performance POLYVAL backend used by `gf128hash.h`.
- Risks: the code exploits Montgomery-form algebra and 8-block batching; understanding correctness requires following both the Karatsuba split and the reduction derivation in the comments. Any key-power ordering mismatch breaks everything.
- Study notes: the comments are unusually strong here and worth reading first; they explain both the finite-field math and why batching 8 blocks amortizes reduction cost.
