## `sources/bpf-next/lib/raid/xor/alpha/xor.c`
- Alpha-specific RAID5 XOR backend: defines EV5/EV6 hand-written assembly entrypoints for 2-5 source buffers, plus prefetching variants, then wraps them with `DO_XOR_BLOCKS(...)` into `xor_gen_alpha` / `xor_gen_alpha_prefetch`.
- Key integration objects are `xor_block_alpha` and `xor_block_alpha_prefetch`; dependencies are `xor_impl.h` macros and arch selection in `xor_arch.h`. The code assumes 64-byte chunking (`srl $16, 6`) and careful load/use scheduling, so correctness and performance both depend on the caller honoring alignment/size contracts from the XOR core.

## `sources/bpf-next/lib/raid/xor/alpha/xor_arch.h`
- Alpha arch hook for XOR init: exports the two Alpha templates and picks policy at boot.
- `arch_xor_init()` forces `xor_block_alpha_prefetch` on EV6 via `implver() == IMPLVER_EV6`; otherwise it registers generic `8regs`/`32regs` plus both Alpha variants for benchmarking. Study note: this file is policy only, with CPU feature detection delegated to `<asm/special_insns.h>`.

## `sources/bpf-next/lib/raid/xor/arm/xor-neon-glue.c`
- ARM NEON glue layer: wraps `xor_gen_neon_inner()` with `kernel_neon_begin()` / `kernel_neon_end()` and exposes `xor_block_neon`.
- Its role is to keep SIMD state management outside the generated/vectorized implementation. Risk: any direct call into `xor_gen_neon_inner()` without this wrapper would violate kernel NEON usage rules.

## `sources/bpf-next/lib/raid/xor/arm/xor-neon.c`
- Builds a NEON-capable XOR implementation by reusing the generic `../xor-8regs.c` logic under NEON-friendly compiler settings, then emitting dispatch glue with `__DO_XOR_BLOCKS(neon_inner, ...)`.
- Important configuration is `__ARM_NEON__` plus GCC-only `#pragma GCC optimize "tree-vectorize"`; `NO_TEMPLATE` suppresses the generic template export. Study note: this is intentionally compiler-vectorized C, not explicit intrinsics.

## `sources/bpf-next/lib/raid/xor/arm/xor.c`
- ARM scalar/inline-asm backend using `ldmia`/`stmia` and fixed register assignments to process 2-5 source buffers.
- `xor_arm4regs_{2..5}` are wrapped by `DO_XOR_BLOCKS(arm4regs, ...)` into `xor_block_arm4regs`; dependencies are `xor_impl.h` and ARM register conventions. Risk: register pinning (`r4`..`lr`) and chunk-size math differ between variants (`/4` vs `/2`), so this code is tightly coupled to ARM ABI/compiler behavior.

## `sources/bpf-next/lib/raid/xor/arm/xor_arch.h`
- ARM XOR arch registration policy: always registers scalar/generic templates, optionally NEON.
- `arch_xor_init()` adds `xor_block_arm4regs`, `xor_block_8regs`, `xor_block_32regs`, and under `CONFIG_KERNEL_MODE_NEON` registers `xor_block_neon` if `cpu_has_neon()`. Integration note: the inner NEON symbol `xor_gen_neon_inner()` is declared here for glue/implementation linkage.

## `sources/bpf-next/lib/raid/xor/arm64/xor-neon-glue.c`
- AArch64 SIMD glue generator: `XOR_TEMPLATE(name)` emits guarded wrappers and `xor_block_template` objects for both `neon` and `eor3`.
- Uses `scoped_ksimd()` from `<asm/simd.h>` to bracket SIMD usage. Study note: this file is pure integration scaffolding; actual math lives in `xor-neon.c`.

## `sources/bpf-next/lib/raid/xor/arm64/xor-neon.c`
- AArch64 vector backend implementing NEON XOR for 2-5 inputs and an `eor3`-accelerated path for 3-5 inputs using SHA3 extension instructions.
- `__DO_XOR_BLOCKS(neon_inner, ...)` and `__DO_XOR_BLOCKS(eor3_inner, ...)` generate dispatchers; dependencies are NEON intrinsics, `ARM64_ASM_PREAMBLE`, and `xor-neon.h`. Risks are fixed 64-byte loop granularity (`sizeof(uint64x2_t) * 4`) and feature-sensitive inline asm in `eor3()`.

## `sources/bpf-next/lib/raid/xor/arm64/xor-neon.h`
- Header declaring the two AArch64 SIMD dispatch functions: `xor_gen_neon_inner()` and `xor_gen_eor3_inner()`.
- Its only role is linkage between `xor-neon.c`, glue code, and arch init; no policy or validation is present.

## `sources/bpf-next/lib/raid/xor/arm64/xor_arch.h`
- AArch64 XOR init policy: always registers generic scalar backends, then chooses one SIMD backend if NEON exists.
- `cpu_have_named_feature(SHA3)` selects `xor_block_eor3`; otherwise `xor_block_neon`. Integration risk: unlike some other arches, it registers only one SIMD specialization, not both for benchmarking.

## `sources/bpf-next/lib/raid/xor/loongarch/xor_arch.h`
- LoongArch init policy for RAID5 XOR: registers generic scalar and prefetch variants, then optional LSX/LASX SIMD templates.
- Comments explain why vector backends are benchmarked alongside scalar ones instead of being forced. Dependencies are CPU feature globals from `<asm/cpu-features.h>` and external `xor_block_lsx` / `xor_block_lasx`.

## `sources/bpf-next/lib/raid/xor/loongarch/xor_simd.c`
- LoongArch SIMD implementation source: instantiates `xor_template.c` twice, once for LSX and once for LASX, by defining per-ISA load/store/XOR macros.
- `LINE_WIDTH` is fixed at 64 bytes, matching cache-line-oriented processing. Study note: this file is mostly preprocessor metaprogramming; the real loop skeleton is shared in `xor_template.c`.

## `sources/bpf-next/lib/raid/xor/loongarch/xor_simd.h`
- Interface header exposing LSX/LASX raw SIMD XOR kernels `__xor_{lsx,lasx}_{2..5}` under their respective config guards.
- Separation from glue keeps SIMD instructions out of non-FPU critical sections; the ABI is the standard low-level XOR kernel signature used by `DO_XOR_BLOCKS`.

## `sources/bpf-next/lib/raid/xor/loongarch/xor_simd_glue.c`
- Glue generator for LoongArch SIMD backends: `MAKE_XOR_GLUES(flavor)` emits inner dispatchers, FPU-guarded wrappers, and `xor_block_template` objects.
- Uses `kernel_fpu_begin()` / `kernel_fpu_end()` rather than inlining SIMD state handling into the raw kernels. Integration role: this is the point where architecture-specific primitives become selectable XOR templates.

## `sources/bpf-next/lib/raid/xor/loongarch/xor_template.c`
- Shared template implementing 2-5 source XOR loops over `LINE_WIDTH` chunks using macro-supplied load/XOR/store sequences.
- Important symbols are `XOR_FUNC_NAME(nr)`, `LD_INOUT_LINE`, `LD_AND_XOR_LINE`, and `ST_LINE`; every instantiation relies on the caller to define them correctly. Risk: there are no remainder paths, so size/alignment assumptions must be enforced by higher layers.

## `sources/bpf-next/lib/raid/xor/powerpc/xor_arch.h`
- PowerPC XOR init policy: registers generic scalar templates and conditionally Altivec.
- `cpu_has_feature(CPU_FTR_ALTIVEC)` gates `xor_block_altivec` under `CONFIG_ALTIVEC`. Study note: unlike x86/alpha forced paths, this backend is benchmarked alongside generics.

## `sources/bpf-next/lib/raid/xor/powerpc/xor_vmx.c`
- Altivec implementation using vector C types and `vec_xor`, with a simplified fallback macro mode for Sparse.
- `__xor_altivec_{2..5}` process four vector lanes per iteration and are wrapped by `__DO_XOR_BLOCKS(altivec_inner, ...)`. Risk: the code assumes 16-byte vector objects and relies on the glue file to ensure Altivec is enabled before execution.

## `sources/bpf-next/lib/raid/xor/powerpc/xor_vmx.h`
- Header declaring `xor_gen_altivec_inner()` for linkage between the Altivec implementation and the state-management wrapper.
- The comment makes the design intent explicit: no Altivec instructions should escape the enable/disable block.

## `sources/bpf-next/lib/raid/xor/powerpc/xor_vmx_glue.c`
- PowerPC Altivec glue: disables preemption, enables kernel Altivec, runs `xor_gen_altivec_inner()`, then restores state.
- Exposes `xor_block_altivec` as the selectable template. Risk: preemption/state management is manual here, so this wrapper is mandatory for correctness.

## `sources/bpf-next/lib/raid/xor/riscv/xor-glue.c`
- RISC-V vector glue: `DO_XOR_BLOCKS(vector_inner, xor_regs_*_)` turns assembly entrypoints into the generic `xor_gen_vector_inner()` dispatcher, then wraps it with `kernel_vector_begin/end`.
- `xor_block_rvv` is the integration object exposed to arch init. Study note: the actual RVV math is entirely in `xor.S`.

## `sources/bpf-next/lib/raid/xor/riscv/xor.S`
- RVV assembly kernels `xor_regs_2_` through `xor_regs_5_` that XOR bytes with dynamic vector length via `vsetvli`.
- The loops consume `a0` bytes until zero, updating source/dest pointers by the actual vector length each iteration. Risk: this is byte-granular and flexible, but correctness depends on the surrounding vector-state wrapper and exported symbol ABI.

## `sources/bpf-next/lib/raid/xor/riscv/xor_arch.h`
- RISC-V XOR arch policy: always registers generic scalar backends and adds RVV if `CONFIG_RISCV_ISA_V` and `has_vector()` are true.
- This is a benchmarked registration path, not a forced selection path.

## `sources/bpf-next/lib/raid/xor/s390/xor.c`
- s390-specific XOR backend using the `xc` instruction to XOR memory blocks directly, with `exrl` handling sub-256-byte tails.
- `xor_xc_{2..5}` are wrapped into `xor_block_xc`; the implementation processes 256-byte chunks and mutates pointers/byte counts in inline asm. Study note: this backend is unusual because the machine instruction directly encodes the memory XOR operation instead of loading to registers first.

## `sources/bpf-next/lib/raid/xor/s390/xor_arch.h`
- s390 policy is simple: `arch_xor_init()` force-selects `xor_block_xc`.
- There is no benchmarking or fallback registration here; the architecture treats `xc` as the canonical best implementation.

## `sources/bpf-next/lib/raid/xor/sparc/xor-sparc32.c`
- SPARC32 backend using `ldd/std` plus integer-register XORs across 64-byte chunks (`8` longs per iteration).
- `sparc_{2..5}` are wrapped into `xor_block_SPARC`. Risk: large clobber lists and unrolled inline asm make this sensitive to ABI/compiler expectations, with no tail handling beyond exact chunk loops.

## `sources/bpf-next/lib/raid/xor/sparc/xor-sparc64-glue.c`
- SPARC64 glue exports two assembly families, `VIS` and `Niagara`, by declaring their raw entrypoints and wrapping them with `DO_XOR_BLOCKS`.
- Integration objects are `xor_block_VIS` and `xor_block_niagara`; selection policy lives in `xor_arch.h`.

## `sources/bpf-next/lib/raid/xor/sparc/xor-sparc64.S`
- SPARC64 assembly implementations for VIS and Niagara block/twin-load instructions, heavily optimized around 64/128-byte aligned bulk processing.
- Dependencies include FPU/VIS state (`%fprs`), ASI registers, cache/membar semantics, and SPARC linkage macros. Risks are explicit in the header comment: strict alignment/length preconditions (`64-byte aligned`, `len & 127 == 0`, `len >= 256`) must already hold.

## `sources/bpf-next/lib/raid/xor/sparc/xor_arch.h`
- SPARC init policy splits by 32-bit vs 64-bit build: SPARC64 force-selects VIS or Niagara based on chip type, SPARC32 benchmarks generic plus `SPARC`.
- Important configuration comes from `__sparc__`, `__arch64__`, `tlb_type`, and `sun4v_chip_type`. Study note: this is one of the few arch headers with separate compile-time platform branches.

## `sources/bpf-next/lib/raid/xor/tests/Makefile`
- KUnit build hook for XOR tests: adds `xor_kunit.o` when `CONFIG_XOR_KUNIT_TEST` is enabled.
- No generation logic or special flags; this is the minimal entry point tying tests into kbuild.

## `sources/bpf-next/lib/raid/xor/tests/xor_kunit.c`
- KUnit coverage for the XOR library: compares `xor_gen()` against a byte-wise reference across random buffer counts, lengths, and alignments.
- Key test controls are `XOR_KUNIT_SEED`, `XOR_KUNIT_MAX_BYTES`, `XOR_KUNIT_MAX_BUFFERS`, and `XOR_KUNIT_NUM_TEST_ITERS`; `vmalloc()` plus guard pages help catch overreads, including in assembly backends. Risk/study note: lengths are rounded to 512 and alignments to 64 to match the core API contract rather than testing unsupported inputs.

## `sources/bpf-next/lib/raid/xor/um/xor_arch.h`
- UML simply reuses the x86 arch policy by including `../x86/xor_arch.h`.
- Integration implication: user-mode Linux inherits x86 feature-selection semantics rather than defining its own XOR backend set.

## `sources/bpf-next/lib/raid/xor/x86/xor-avx.c`
- x86 AVX backend using `ymm` registers and 512-byte loop bodies generated from `BLOCK16()` macro expansion.
- `xor_avx_{2..5}` are wrapped into `xor_gen_avx_inner()` and exposed as `xor_block_avx`, with `kernel_fpu_begin/end` guarding use. Risk: selection only checks `AVX` and `OSXSAVE` in `xor_arch.h`, while the code assumes aligned `vmovdqa` accesses and no tail bytes.

## `sources/bpf-next/lib/raid/xor/x86/xor-mmx.c`
- Legacy x86 MMX backends: one tuned family for PII (`128`-byte loops) and one for P5 (`64`-byte loops), both exposed as separate templates.
- The file uses extensive inline asm macro generation, plus operand-limit workarounds in 5-source paths via dummy `asm("" : "+r"(p4), "+r"(p5))`. Study note: this code is highly compiler-era-specific and shows explicit accommodation for old GCC operand limits.

## `sources/bpf-next/lib/raid/xor/x86/xor-sse.c`
- x86 SSE backend with two families: normal SSE and `pf64` variants using different prefetch patterns, each supporting 2-5 sources.
- Important symbols are the prefetch/load/store/XOR macros and `DO_XOR_BLOCKS(sse_inner, ...)` / `DO_XOR_BLOCKS(sse_pf64_inner, ...)`; wrappers use `kernel_fpu_begin/end`. Risk: all loads/stores are `movaps`, so alignment requirements are strict and implicit.

## `sources/bpf-next/lib/raid/xor/x86/xor_arch.h`
- x86 XOR init policy: force AVX when available with OSXSAVE, else register SSE variants, else MMX, else generic scalar implementations.
- This file is the main x86 feature gatekeeper via `boot_cpu_has()` and `CONFIG_X86_64`. Study note: AVX is forced, but SSE/MMX are benchmarked among themselves rather than forced.

## `sources/bpf-next/lib/raid/xor/xor-32regs-prefetch.c`
- Generic scalar XOR implementation using eight temporary registers plus software prefetching for destination and sources.
- `xor_32regs_p_{2..5}` handle one 8-word chunk per iteration, with the `lines = ... - 1` plus `goto once_more` structure ensuring the final prefetched chunk is processed. Risk: the control flow is subtle and only valid when the caller supplies sizes that are multiples of 8 words.

## `sources/bpf-next/lib/raid/xor/xor-32regs.c`
- Generic high-register-pressure scalar backend storing eight words in locals before XORing 2-5 sources.
- Exported as `xor_block_32regs` via `DO_XOR_BLOCKS(32regs, ...)`; this is the baseline non-prefetch “wide scalar” implementation used across many arches.

## `sources/bpf-next/lib/raid/xor/xor-8regs-prefetch.c`
- Simpler generic scalar backend doing direct in-place XORs with software prefetch hints, one 8-word chunk at a time.
- Like the 32regs prefetch version, it uses `lines = ... - 1` and a labeled last-iteration path. Study note: this is the lowest-complexity generic prefetch implementation and a useful correctness reference for more optimized backends.

## `sources/bpf-next/lib/raid/xor/xor-8regs.c`
- Minimal generic scalar XOR routines for 2-5 sources, operating directly on `p1[0..7]` each iteration.
- `NO_TEMPLATE` can suppress exporting `xor_block_8regs`, which is how ARM NEON reuses the code for compiler vectorization. Risk: there is no remainder handling or runtime validation here.

## `sources/bpf-next/lib/raid/xor/xor-core.c`
- Core RAID5 XOR dispatcher: defines the public `xor_gen()` API, maintains registered/forced templates, benchmarks implementations, and installs the chosen backend via a static call.
- Key symbols are `DEFINE_STATIC_CALL_NULL(xor_gen_impl, ...)`, `xor_register()`, `xor_force()`, `calibrate_xor_blocks()`, and `arch_xor_init()`. Risks/study notes: the API contract is enforced only with `WARN_ON_ONCE`, non-module builds temporarily use the first registered template until delayed calibration runs, and benchmark selection measures only the 1-source case over `BENCH_SIZE=4096`.

## `sources/bpf-next/lib/raid/xor/xor_impl.h`
- Shared internal interface for RAID5 XOR backends: defines `struct xor_block_template`, registration APIs, and the `__DO_XOR_BLOCKS` / `DO_XOR_BLOCKS` dispatch macros.
- The dispatch macro chunks `src_cnt` in groups of up to four source buffers and repeatedly applies low-level 1-4 source handlers to `dest`; this explains why backend files implement `_2`..`_5` functions even though the public API accepts arbitrary `src_cnt`.

## `sources/bpf-next/lib/raid6/Makefile`
- Kbuild recipe for RAID6 PQ support, including core objects, arch-specific syndrome/recovery objects, generated sources, and the `mktables` host tool.
- Important build mechanics are `unroll.awk`-generated files (`int*.c`, `altivec*.c`, `vpermxor*.c`, `neon*.c`, `s390vx*.c`) and per-object flags such as Altivec and NEON FPU settings. Study note: this directory relies heavily on code generation at build time.

## `sources/bpf-next/lib/raid6/algos.c`
- RAID6 algorithm registry and runtime selector: lists syndrome-generation and recovery backends, benchmarks generation when enabled, and installs the best available implementation in `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Dependencies include `struct raid6_calls`, `struct raid6_recov_calls`, `raid6_gfmul`, jiffies timing, and optional `CONFIG_RAID6_PQ_BENCHMARK`. Risk: selection order mixes priority checks with benchmarking, so backend priority can short-circuit benchmarking when benchmarking is disabled.

## `sources/bpf-next/lib/raid6/avx2.c`
- x86 AVX2 RAID6 syndrome generation and read-modify-write XOR-syndrome acceleration, with x1/x2/x4 unroll variants.
- Core math is GF(2^8) multiply-by-2 using signed-byte compare plus `0x1d` reduction, expressed in YMM ops; integration objects are `raid6_avx2x1`, `raid6_avx2x2`, and `raid6_avx2x4`. Risks are strict AVX2/AVX feature dependence, heavy inline asm, and non-temporal stores that assume large aligned streams.

## `sources/bpf-next/lib/raid6/avx512.c`
- x86 AVX512 RAID6 syndrome and XOR-syndrome backends, structurally parallel to AVX2 but widened to ZMM and mask-register operations.
- Important symbols are `raid6_avx512_constants`, `raid6_have_avx512()`, and the x1/x2/x4 `raid6_calls` objects. Study note: the GF multiply step uses `vpcmpgtb` + `vpmovm2b` rather than table lookups, and selection priority is higher than AVX2.

## `sources/bpf-next/lib/raid6/loongarch.h`
- LoongArch RAID6 portability header: abstracts kernel/user-space SIMD capability checks and FPU guards.
- In-kernel it includes `<asm/cpu-features.h>` and `<asm/fpu.h>`; in userspace it maps to `getauxval(AT_HWCAP)` and no-op FPU guards. Integration role: shared by LoongArch syndrome and recovery files.

## `sources/bpf-next/lib/raid6/loongarch_simd.c`
- LoongArch LSX/LASX RAID6 syndrome and XOR-syndrome backends, implementing both P and Q updates directly with vector ops.
- Each backend exports a `struct raid6_calls` with priority `0`, deliberately allowing scalar competition; the GF multiply-by-2 step is open-coded with sign-mask, shift, and `0x1d` reduction. Risk: performance policy is intentionally conservative because future microarchitectures may not favor vector code.

## `sources/bpf-next/lib/raid6/mktables.c`
- Host-side code generator that prints C definitions for RAID6 finite-field lookup tables: `raid6_gfmul`, `raid6_vgfmul`, `raid6_gfexp`, `raid6_gflog`, `raid6_gfinv`, and `raid6_gfexi`.
- Core helpers are `gfmul()` and `gfpow()`, using the standard RAID6 polynomial reduction with `0x1d`. Study note: many recovery backends depend on the 32-byte `raid6_vgfmul` layout for nibble-shuffle lookups.

## `sources/bpf-next/lib/raid6/mmx.c`
- x86-32 MMX RAID6 syndrome generators with x1 and x2 unroll factors; no XOR-syndrome acceleration is implemented here.
- Depends on `raid6_mmx_constants.x1d`, `kernel_fpu_begin/end`, and MMX availability via `boot_cpu_has(X86_FEATURE_MMX)`. Risk: recovery support is absent (`xor_syndrome = NULL`), so this backend only contributes to generation selection.

## `sources/bpf-next/lib/raid6/neon.c`
- ARM/AArch64 NEON wrapper layer for generated RAID6 syndrome/xor-syndrome implementations in `neon{1,2,4,8}.c`.
- `RAID6_NEON_WRAPPER(n)` emits FPU-guarded `raid6_calls` objects and preserves the rule that all actual NEON instructions stay inside `scoped_ksimd()`. Study note: this mirrors the RAID5 XOR NEON design.

## `sources/bpf-next/lib/raid6/neon.h`
- Header declaring generated NEON syndrome functions plus the NEON inner recovery helpers used by `recov_neon.c`.
- Its ABI is split between high-level syndrome generators (`raid6_neonN_*_real`) and byte-vector recovery primitives (`__raid6_*_recov_neon`).

## `sources/bpf-next/lib/raid6/recov.c`
- Generic scalar RAID6 recovery: reconstructs either two missing data blocks or one data block plus P by recomputing delta syndromes and applying GF lookup tables.
- Important symbols are `raid6_2data_recov_intx1`, `raid6_datap_recov_intx1`, `raid6_recov_intx1`, and the use of `raid6_get_zero_page()` plus temporary reuse of failed-page buffers. Study note: this file is the clearest algorithmic reference for all vectorized recovery backends.

## `sources/bpf-next/lib/raid6/recov_avx2.c`
- AVX2-accelerated RAID6 recovery backend for two-data and data+P failure cases, using `raid6_vgfmul` nibble tables and YMM shuffles instead of scalar table loads.
- Integration object is `raid6_recov_avx2`; dependencies include the already-selected `raid6_call.gen_syndrome()` and x86 FPU state management. Risk: separate 32-bit and 64-bit asm paths increase maintenance burden.

## `sources/bpf-next/lib/raid6/recov_avx512.c`
- AVX512 recovery backend structurally similar to AVX2 but widened to ZMM, with two-data and data+P recovery helpers.
- Exports `raid6_recov_avx512` at priority `3`, above AVX2; dependencies are the vector lookup table layout and full AVX512 feature set. Study note: like the syndrome code, it uses byte-shuffle table lookup rather than arithmetic GF reduction.

## `sources/bpf-next/lib/raid6/recov_loongarch_simd.c`
- LoongArch LSX/LASX recovery backends for dual-data and data+P failures, vectorizing the same nibble-table method used on x86/NEON.
- Exports `raid6_recov_lsx` and `raid6_recov_lasx` with priorities `1` and `2`; dependencies include `raid6_vgfmul`, zero-page substitution, and `kernel_fpu_begin/end`. Risk: the code is very register-dense and split by ISA width, so it is harder to audit than the scalar reference.

## `sources/bpf-next/lib/raid6/recov_neon.c`
- NEON recovery wrapper: computes delta syndromes with the selected generator, then calls NEON inner helpers for the actual GF table math.
- Exports `raid6_recov_neon` at high priority `10`, gated by `cpu_has_neon()`. Integration note: this backend delegates all vector math to `recov_neon_inner.c`, keeping state management and RAID6 orchestration here.

## `sources/bpf-next/lib/raid6/recov_neon_inner.c`
- Explicit NEON-intrinsics implementation of the two RAID6 recovery kernels, using nibble extraction plus `vqtbl1q_u8` table lookups into `pbmul`/`qmul`.
- Includes an AArch32 compatibility implementation of `vqtbl1q_u8()` because only 64-bit `vtbl.8` exists there. Study note: this is a direct vectorized counterpart to the scalar loops in `recov.c`.

## `sources/bpf-next/lib/raid6/recov_rvv.c`
- RISC-V vector recovery backend using RVV gather/shuffle operations over 16-byte chunks to implement both two-data and data+P recovery.
- Important symbols are the internal helpers `__raid6_2data_recov_rvv()` / `__raid6_datap_recov_rvv()`, `kernel_vector_begin/end`, and `raid6_recov_rvv`. Risk: the code hard-sets `vsetvli` for 16 bytes and relies on RVV gather semantics plus precomputed `raid6_vgfmul` layout.

## `sources/bpf-next/lib/raid6/recov_s390xc.c`
- s390 recovery backend combining bulk `xc` block XOR with scalar GF table application over 256-byte blocks.
- `xor_block()` is the key primitive, and both recovery routines follow the generic delta-syndrome method from `recov.c`. Study note: this backend is hybrid rather than fully vectorized, using the architecture’s strong memory-XOR instruction for the bulk linear step.
