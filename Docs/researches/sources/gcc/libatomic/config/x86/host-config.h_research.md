# Research: sources/gcc/libatomic/config/x86/host-config.h

## Purpose
Defines x86 libatomic ifunc selection and inline helper overrides for wide atomics, especially 8-byte support on 32-bit x86 and 16-byte support on x86_64.

## Important APIs/Data Structures
- `load_feat1()` lazily reads cached CPUID feature bits from `__libat_feat1`, initializing them through `__libat_feat1_init()` if needed.
- `IFUNC_COND_1`, `IFUNC_COND_2`, and `IFUNC_NCOND(N)` describe runtime availability of `CMPXCHG8B`, `CMPXCHG16B`, and AVX-backed 16-byte load/store fast paths.
- `MAYBE_HAVE_ATOMIC_*` and `HAVE_ATOMIC_*` macros advertise wide-atomic capability to generic code.
- Inline `atomic_compare_exchange_n`, `atomic_load_n`, and `atomic_store_n` override generic builtins in some x86_64 16-byte configurations.

## Control Flow
When `HAVE_IFUNC` is enabled, the header chooses the relevant CPUID register (`ecx` on x86_64, `edx` on 32-bit x86), then builds runtime condition macros around `load_feat1()`. On x86_64, one condition tests for both AVX and `CMPXCHG16B`, while a second tests only `CMPXCHG16B`; on 32-bit x86, the single condition tests `CMPXCHG8B`. If a 16-byte alternate is being compiled on x86_64, the header supplies an inline CAS wrapper using `__sync_val_compare_and_swap_16`; for the strongest alternate it also overrides 16-byte load/store with `vmovdqa` and `mfence`.

## Dependencies
- `<cpuid.h>` and the global `__libat_feat1` state defined in `config/x86/init.c`.
- GCC builtins `__atomic_load_n`, `__atomic_store_n`, and `__sync_val_compare_and_swap_16`.
- AVX and `CMPXCHG16B` hardware support on x86_64; `CMPXCHG8B` on 32-bit x86.

## Integration Points
Generic libatomic size-specialized sources include this header while generating x86 entry points. The macros influence which implementations are emitted and which ifunc alternative is selected at runtime, while the inline helpers provide the actual operations for some 16-byte cases.

## Risks
The file combines capability declaration and implementation override, so an incorrect `IFUNC_ALT` assumption can produce mismatched helper macros and generated code. The AVX-based load/store path assumes vendor guarantees about atomic 16-byte `vmovdqa` on aligned addresses, which is why `init.c` filters AVX support by vendor. Because `load_feat1()` treats cached value `0` as “uninitialized,” CPUs with genuinely zero relevant bits repeatedly re-run initialization.

## Test/Build Signals
Relevant build coverage includes 32-bit x86 with `CMPXCHG8B`, x86_64 with only `CMPXCHG16B`, and x86_64 with both `CMPXCHG16B` and vendor-approved AVX. Runtime signals should confirm ifunc dispatch chooses the expected alternate and that 16-byte load/store atomics remain correct and aligned as required.
