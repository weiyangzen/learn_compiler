# Research: sources/gcc/libgcc/config/loongarch/cpuinfo.c

## Purpose
This file performs runtime CPU feature discovery for LoongArch function multiversioning support, caching the result in a hidden global bitmask.

## Important APIs/Data Structures
- The main exported routine is `__init_loongarch_features_resolver(void)`.
- Hidden global `__loongarch_feature_bits.features` stores the discovered `loongarch_fmv_feature_mask` bits.
- The implementation uses `__builtin_loongarch_cpucfg`, `getauxval(AT_HWCAP)`, and feature constants from `common/config/loongarch/cpu-features.h`.

## Control Flow
- The function first returns early if the hidden feature bitmask is already non-zero under a relaxed atomic load.
- It reads `CPUCFG1`, `CPUCFG2`, `CPUCFG3`, and Linux `AT_HWCAP`, then sets feature bits for scalar and atomic capabilities from the CPUCFG registers.
- Vector features `LSX` and `LASX` are sourced from `HWCAP` instead of only CPUCFG because the kernel can disable them at runtime.
- The completed mask is published with a relaxed atomic store for later resolvers to consume.

## Dependencies
- The code depends on `cpu-features.h` for feature index definitions and on `<sys/auxv.h>` when available.
- Linux-provided `AT_HWCAP` definitions are part of the ABI contract; the file even carries local compatibility defines for older glibc versions lacking `HWCAP_LOONGARCH_LSX/LASX`.
- The entire implementation is compiled only when `__has_include(<sys/auxv.h>)` succeeds.

## Integration Points
- This resolver supports GCC's LoongArch FMV dispatch machinery by giving resolver code a stable cached feature mask.
- The hidden global is designed for process-wide reuse so each resolver does not have to re-query the kernel and CPUCFG registers.
- The file bridges raw hardware/OS feature sources and the feature numbering scheme used by GCC-generated multiversion code.

## Risks
- The one-time initialization scheme treats zero as 'uninitialized', so a CPU with genuinely no detected features would repeat the probe on every call.
- The implementation depends on Linux-specific HWCAP behavior for LSX/LASX and may miss features on non-Linux environments that still compile the file.
- Because it uses relaxed atomics and no locking, readers must tolerate racing duplicate initialization work.

## Test/Build Signals
- Build signal includes successful inclusion of `sys/auxv.h` and correct symbol resolution for `getauxval` on supported targets.
- Runtime validation should cover kernels that enable and disable LSX/LASX, since those features are intentionally sourced from `HWCAP` rather than raw CPUCFG bits.
- Resolver correctness is indirectly tested through multiversioned LoongArch functions choosing the expected implementation at runtime.
