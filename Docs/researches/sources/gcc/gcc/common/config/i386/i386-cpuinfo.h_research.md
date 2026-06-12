# Research: sources/gcc/gcc/common/config/i386/i386-cpuinfo.h

## Purpose
This header defines the x86 CPU-vendor, CPU-type, CPU-subtype, feature-priority, and processor-feature enums that the rest of GCC's x86 builtin and dispatch machinery uses.

## Important APIs/Data Structures
The critical data structures are `enum processor_vendor`, `enum processor_types`, `enum processor_subtypes`, `enum feature_priority`, and `enum processor_features`. It also defines helper macros such as `SIZE_OF_CPU_FEATURES`, `M_VENDOR`, `M_CPU_TYPE`, and `M_CPU_SUBTYPE` for encoding builtin match ids.

## Control Flow
There is no runtime flow. The file establishes numbering and ordering contracts consumed elsewhere.

## Dependencies
It is tightly coupled to `cpuinfo.h`, x86 builtin dispatch code, and tables like `isa_names_table` and `processor_alias_table` that assume these enums are append-only and stable.

## Integration Points
`cpuinfo.h` uses these enums to set detected vendor/type/subtype and feature bits. `i386-common.cc` uses the builtin encoding macros in its processor alias table. Function multiversioning and builtin CPU queries also depend on the priority ordering.

## Risks
This header is a contract surface. Reordering existing entries or changing their numbering would break runtime feature encoding, builtin comparisons, and dispatch priority assumptions.

## Test/Build Signals
Signals are mostly indirect: successful compilation of x86 builtin code, correct runtime dispatch, and passing tests that query builtin CPU type, subtype, and feature support.
