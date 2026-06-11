# Research: sources/bpf-next/lib/crypto/x86/sha1-avx2-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha1-avx2-asm.S`
- AVX2 SHA-1 transform optimized for x86_64, processing multiple blocks with a two-block software pipeline and vectorized message-schedule precomputation.
- Core structure is macro-driven: `PRECALC_*` build `W+K` values into a stack workspace, `RR` executes two rounds at a time while switching Boolean functions across the 80-round schedule, and `SHA1_PIPELINED_MAIN_BODY` overlaps hashing of one block with schedule generation for later blocks.
- The generated public symbol is `sha1_transform_avx2`; it requires AVX2 plus BMI1/BMI2-style instructions such as `rorx`, and uses a large aligned stack buffer (`W_SIZE`) plus `vzeroupper`.
- Integration role is pure transform backend for `sha1.h`; it assumes the caller already handled FPU state and CPU feature selection, and it updates `struct sha1_block_state` in place.
- Risks/study notes: this is highly register-renamed code with circular buffer math in `WK()`/`PRECALC_WK()`, so off-by-one errors are hard to audit; the block pipeline also means small-block behavior is intentionally delegated to higher-level selection logic.
