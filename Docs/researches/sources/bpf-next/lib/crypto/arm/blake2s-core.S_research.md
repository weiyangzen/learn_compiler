# Research: sources/bpf-next/lib/crypto/arm/blake2s-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/blake2s-core.S`
Scalar ARM `blake2s_compress()` with explicit message copying to stack and heavily macroized rounds. Key design choices are delayed rotation tracking via `brot`/`drot`, on-demand message word loads from the stack copy, support for misaligned input via a slower copy path, and direct manipulation of the BLAKE2s state/counter/finalization fields laid out in the context. Dependencies are ARM assembler helpers and endian fixups. Risks are in the nontrivial rotate bookkeeping and stack layout; this is optimized scalar code, not merely a transcription of the reference algorithm.
