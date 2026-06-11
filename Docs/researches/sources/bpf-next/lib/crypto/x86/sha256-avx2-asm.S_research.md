# Research: sources/bpf-next/lib/crypto/x86/sha256-avx2-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha256-avx2-asm.S`
- AVX2/BMI2 SHA-256 backend that schedules and hashes two blocks at a time; it also contains a special last-block/single-block path so odd block counts are handled without a separate function.
- `FOUR_ROUNDS_AND_SCHED` is the dual-block analog of the AVX version, operating on `ymm` vectors and storing per-round `W+K` data for both blocks into `_XFER`; `DO_4ROUNDS` replays those scheduled values during the second-block or tail phase.
- Main entrypoint `sha256_transform_rorx` uses `rorx`, `vperm2i128`, `vpshufb`, and `vzeroupper`; it transposes two 64-byte blocks into lane-friendly form, hashes the first block while scheduling both, then reuses the schedule for the second.
- Integration role is the AVX2 path selected by `sha256.h` when AVX2 and BMI2 are present; the wrapper names it as the “avx2” implementation even though the symbol is `sha256_transform_rorx`.
- Risks are tail-path complexity and ABI sensitivity: the function has separate one-block, paired-block, and final-block flows, and correctness depends on subtle `INP_END` comparisons and exact `_XFER` stack indexing.
