# Research: sources/gcc/libatomic/config/linux/arm/host-config.h

## Purpose
Provides Linux-specific ARM host support for libatomic by wiring in kernel helper routines, fallback barriers, and ifunc capability selection for targets that cannot rely solely on compile-time instruction availability.

## Important APIs/Data Structures
- Kernel helper function pointers map to fixed addresses: `__kernel_cmpxchg`, `__kernel_cmpxchg64`, and `__kernel_dmb`.
- `__kernel_helper_version()` exposes the helper-page version used to decide whether 64-bit compare-exchange is available.
- `atomic_compare_exchange_w` and, conditionally, `atomic_compare_exchange_n` wrap the kernel helpers when hardware `strex` support is incomplete.
- `pre_barrier` and `post_barrier` call `__kernel_dmb` when no architectural DMB instruction is available.
- `IFUNC_COND_1`, `IFUNC_COND_2`, `MAYBE_HAVE_ATOMIC_*`, and `IFUNC_NCOND` describe runtime atomic capability alternatives.

## Control Flow
At compile time the header first imports `config/arm/arm-config.h`, then conditionally defines software helpers for word CAS, 64-bit CAS, and barriers depending on `HAVE_STREX`, `HAVE_STREXBHD`, `HAVE_DMB`, and `HAVE_DMB_MCR`. When `HAVE_IFUNC` is enabled, it declares two runtime conditions: full native subword support via `libat_have_strexbhd`, and 64-bit kernel-helper support via helper-page version 5 or newer. Those conditions populate the `MAYBE_HAVE_ATOMIC_*` matrix so libatomic can resolve different implementations for 1-, 2-, 4-, and 8-byte atomics.

## Dependencies
- ARM Linux kernel helper page ABI at fixed `0xffff0fxx` addresses.
- `config/arm/arm-config.h` for compile-time instruction capability macros.
- Generic libatomic code that consumes `atomic_compare_exchange_*`, `pre_barrier`, and `MAYBE_HAVE_ATOMIC_*` definitions.

## Integration Points
This header is the bridge between generic libatomic algorithms and Linux ARM kernel assistance. Generic files such as `cas_n.c`, `load_n.c`, and `store_n.c` use the helpers defined here when native DMB or exclusive instructions are missing. The ifunc-related macros also coordinate with ARM-specific alternate implementations and the constructor-defined `libat_have_strexbhd` state in `init.c`.

## Risks
The fixed-address helper ABI is Linux-specific and assumes a kernel/userspace contract that does not exist on bare-metal or non-Linux ARM environments. `atomic_compare_exchange_w` is not a lock-free loop: if the helper fails, it rereads memory and reports failure, so callers rely on higher-level retry logic. The `libat_have_strexbhd` variable is declared here but initialized nowhere in this subset, suggesting runtime capability selection may depend on build-time alternatives or code outside these files.

## Test/Build Signals
Good signals include ARM Linux builds targeting ARMv5/ARMv6-style helper environments, plus runtime tests that verify 64-bit CAS only becomes available when helper-page version 5 is present. Barrier-sensitive load/store tests on hardware without DMB are especially relevant because this header replaces compiler fences with `__kernel_dmb`.
