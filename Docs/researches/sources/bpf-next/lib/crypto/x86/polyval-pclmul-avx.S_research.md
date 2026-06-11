# Research: sources/bpf-next/lib/crypto/x86/polyval-pclmul-avx.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/polyval-pclmul-avx.S`
- AVX/PCLMULQDQ implementation of POLYVAL that hashes up to 8 blocks per stride using precomputed key powers and a two-step “polynomial multiply then Montgomery reduction” strategy.
- Important macros are `schoolbook1_iteration`/`schoolbook1_noload` for carryless partial products, `schoolbook2` for assembling the 256-bit polynomial from `LO/MI/HI`, `montgomery_reduction` for reduction mod `x^128 + x^127 + x^126 + x^121 + 1`, and `full_stride`/`partial_stride` for 8-block and tail processing.
- Exposed functions are `polyval_mul_pclmul_avx()` for single multiplication and `polyval_blocks_pclmul_avx()` for block evaluation; both depend on `.Lgstar` and the implicit x86_64 SysV register ABI.
- Integration role is low-level backend only: caller must provide the accumulator, precomputed key powers `h^8 ... h^1`, and complete block counts; this file does no feature probing or FPU wrapping itself.
- Risks are mostly algebraic and ABI-related: the Montgomery-form reasoning is nontrivial, partial-stride logic rewinds `KEY_POWERS` based on residual block count, and any change in key-power layout or block ordering would silently break correctness.
