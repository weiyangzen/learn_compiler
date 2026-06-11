# Research: sources/bpf-next/lib/crypto/x86/sha1.h

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha1.h`
- Architecture dispatch layer for SHA-1 on x86_64; installs a `static_call` target and wraps asm transforms in FPU-safe C helpers.
- `DEFINE_X86_SHA1_FN` generates wrappers for SSSE3, AVX, and SHA-NI backends; `sha1_blocks_avx2()` adds a small policy layer that falls back to AVX when fewer than `SHA1_AVX2_BLOCK_OPTSIZE` blocks are present.
- `sha1_blocks()` is the single call site used by generic code, while `sha1_mod_init_arch()` selects the fastest available backend in descending priority: SHA-NI, AVX2+BMI1+BMI2, AVX, then SSSE3.
- Dependencies are CPU feature predicates (`boot_cpu_has`, `cpu_has_xfeatures`), `irq_fpu_usable()`, and `kernel_fpu_begin/end`; the asm files themselves are decoupled from those kernel concerns.
- Risks are mostly selection-policy related: small-block AVX2 avoidance is heuristic, and the wrapper correctness depends on every asm backend preserving the generic state layout exactly.
