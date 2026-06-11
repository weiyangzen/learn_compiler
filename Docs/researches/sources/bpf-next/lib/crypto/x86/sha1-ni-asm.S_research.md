# Research: sources/bpf-next/lib/crypto/x86/sha1-ni-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha1-ni-asm.S`
- SHA-1 backend using Intel SHA extensions; much smaller than the AVX/SSSE3 paths because the round function and schedule updates are offloaded to `sha1rnds4`, `sha1msg1`, `sha1msg2`, and `sha1nexte`.
- `do_4rounds` is the central macro: for each 4-round group it loads/swaps message words, advances the message schedule when applicable, and alternates between `E0`/`E1` while keeping `ABCD` in extension-friendly lane order.
- `sha1_ni_transform` loops over blocks, saves the incoming state for feed-forward addition, executes 80 rounds via five 16-round macro expansions, then restores output ordering before writing back.
- Dependencies are explicit: `PSHUFFLE_BYTE_FLIP_MASK` for endianness conversion, SysV x86_64 calling convention, and a caller that guarantees nonzero block count as noted in the comment.
- Main risks are state-packing subtlety and structure-layout assumptions; the code continuously shuffles between digest order and SHA-NI operand order, so any wrapper mismatch would corrupt the hash silently.
