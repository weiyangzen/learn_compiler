# Research: sources/gcc/libatomic/config/x86/init.c

## Purpose
Initializes the cached x86 CPUID feature state used by libatomic ifunc selection, with extra vendor filtering for the AVX-based 16-byte load/store optimization on x86_64.

## Important APIs/Data Structures
- `unsigned int __libat_feat1` is the global cached feature register consumed by `load_feat1()` in `config/x86/host-config.h`.
- `__libat_feat1_init()` performs CPUID probing and returns the filtered feature bits.
- The function uses `__get_cpuid`, `__cpuid`, and vendor signature constants such as `signature_INTEL_ecx`, `signature_AMD_ecx`, `signature_CENTAUR_ecx`, and `signature_SHANGHAI_ecx`.

## Control Flow
When `HAVE_IFUNC` is enabled, `__libat_feat1_init()` zeroes the chosen feature register variable, then calls `__get_cpuid(1, ...)`. On x86_64, if both AVX and `CMPXCHG16B` appear present, it performs a second CPUID vendor query and clears the AVX bit unless the vendor is Intel, AMD, qualifying Centaur/Zhaoxin, or Shanghai. Finally it stores the filtered feature bits into `__libat_feat1` with a relaxed atomic store and returns the value.

## Dependencies
- `libatomic_i.h`.
- `<cpuid.h>` via the header that declares `FEAT1_REGISTER`.
- `config/x86/host-config.h`, which depends on this definition and the global variable.

## Integration Points
This file is the runtime initialization half of the x86 ifunc mechanism. `load_feat1()` in the host-config header uses the cached value from here to decide whether wide atomics can use `CMPXCHG8B`, `CMPXCHG16B`, or the AVX-backed 16-byte load/store fast path.

## Risks
The vendor allowlist is necessarily incomplete and policy-heavy: unsupported vendors with safe AVX atomic moves will be conservatively downgraded, while any mistaken allowlist entry could enable a non-atomic path. Because zero is both the default cache value and a valid “no relevant features” result, feature-less CPUs may repeat initialization each time `load_feat1()` is called.

## Test/Build Signals
Good validation includes CPUID-based unit checks for supported and unsupported vendors and runtime confirmation that AVX-backed 16-byte load/store is selected only on the intended vendor set. Successful ifunc-enabled builds also depend on this file providing the sole definition of `__libat_feat1`.
