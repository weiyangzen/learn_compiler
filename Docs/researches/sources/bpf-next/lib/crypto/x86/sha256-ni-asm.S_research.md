# Research: sources/bpf-next/lib/crypto/x86/sha256-ni-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha256-ni-asm.S`
- Intel SHA extension backend for SHA-256, with both a normal block transform (`sha256_ni_transform`) and a specialized dual-message finalization helper (`sha256_ni_finup2x`).
- `do_4rounds` drives the block transform using `sha256rnds2`, `sha256msg1`, and `sha256msg2`, while carefully repacking state between memory order (`DCBA`/`HGFE`) and the extension-friendly split form (`ABEF`/`CDGH`).
- `sha256_ni_finup2x` is more unusual: it hashes two equal-length messages in parallel from a shared initial context, handling buffered bytes, padding, optional extra count-only block, and final digest byte-swapping entirely in assembly.
- Dependencies include the constant table `K256`, `PSHUFFLE_BYTE_FLIP_MASK`, and exact `struct __sha256_ctx` field offsets assumed by the finup helper; those offsets are asserted in `sha256.h`.
- Risks/study notes: `finup2x` is performance-specialized but structurally brittle because it mixes context-buffer state, two message streams, and final padding state machine logic in one routine.
