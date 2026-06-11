# Research: sources/bpf-next/lib/crypto/x86/sha1-ssse3-and-avx.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha1-ssse3-and-avx.S`
- Shared macro source that instantiates both `sha1_transform_ssse3` and `sha1_transform_avx`; the AVX variant is mostly the SSSE3 algorithm with VEX-encoded instructions and slightly different scheduling macros.
- Important pieces are `SHA1_VECTOR_ASM`, `SHA1_PIPELINED_MAIN_BODY`, `RR`, and the `W_PRECALC_*` families; message scheduling uses a 64-entry circular buffer on the stack and swaps in different vector primitives via macro redefinition.
- The SSSE3 half uses `pshufb`/`palignr`; the AVX half redefines the same scheduler with `vpshufb`, `vpalignr`, `vpaddd`, `vpxor`, and `vmovdqu`, then reuses the exact same scalar round body.
- Integration role is backend selection target for `sha1.h`; it does no feature detection, only provides the optimized transforms once wrappers have entered FPU context.
- Risks/study notes: this file relies on macro mutation (`.purgem`, redefining `xmm_mov`, scheduler macros) rather than duplicated functions, which keeps logic aligned but makes auditing harder because SSSE3 and AVX semantics are intertwined in one source.
