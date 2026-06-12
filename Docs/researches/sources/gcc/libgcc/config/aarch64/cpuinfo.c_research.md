# Research: sources/gcc/libgcc/config/aarch64/cpuinfo.c

## Purpose
This file initializes the hidden `__aarch64_cpu_features` bitmap used by function multiversioning and some SME support helpers.

## Important APIs/Data Structures
The main data structure is `__aarch64_cpu_features`, currently just a `features` bitmask with hidden visibility. Important entry points are `__init_cpu_features_resolver` for ifunc-style initialization and the constructor `__init_cpu_features`.

## Control Flow
The core constructor reads `AT_HWCAP` through `AT_HWCAP4`, translates individual hardware capability bits into GCC internal `FEAT_*` bits, adds `FEAT_INIT`, and atomically stores the result. The resolver path performs the same translation from an ABI-defined ifunc argument block when invoked by an ifunc resolver instead of a constructor. Both paths short-circuit if the features bitmap was already initialized.

## Dependencies
It depends on `common/config/aarch64/cpuinfo.h`, `getauxval` support via `<sys/auxv.h>`, and GCC’s internal `FEAT_*` numbering matching the bit positions used by assembly clients.

## Integration Points
`__arm_get_current_vg.S` reads this bitmap directly, and FMV dispatchers can consume it elsewhere in libgcc/GCC-generated code. The file also provides a shared runtime capability baseline for LSE/SME-adjacent helpers.

## Risks
Feature-to-bit mapping must stay synchronized with GCC’s internal CPU feature definitions. Because initialization is only guarded by a relaxed atomic “already nonzero” test, future extensions must preserve the invariant that zero means uninitialized.

## Test/Build Signals
Build signals are successful inclusion of `cpuinfo.h` and `getauxval` interfaces. Runtime signals are the feature bitmap reflecting host HWCAP bits accurately and being initialized both for constructor-based startup and ifunc resolver entry.
