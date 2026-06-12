# Research: sources/gcc/gcc/common/config/i386/i386-isas.h

## Purpose
This header is the canonical x86 ISA-name table shared across builtin CPU support, driver logic, and tests.

## Important APIs/Data Structures
Its main structure is `_isa_names_table`, with fields `(name, feature, priority, option)`. The file then uses macro wrappers `ISA_NAMES_TABLE_START`, `ISA_NAMES_TABLE_ENTRY`, and `ISA_NAMES_TABLE_END` to emit a table of user-visible ISA strings such as `sse4.2`, `avx512f`, `x86-64-v3`, `avx10.1`, and many newer AMX/APX-era features.

## Control Flow
There is no local runtime flow. The macro indirection allows different consumers to instantiate the same logical mapping either as a real array or as generated assertions.

## Dependencies
It depends on `processor_features` and `feature_priority` enums from `i386-cpuinfo.h`. The comment explicitly notes reuse by `i386-builtins.cc`, `driver-i386.cc`, and `gcc.target/i386/builtin_target.c`.

## Integration Points
This table is the shared naming contract between frontend/builtin logic, driver option suggestion logic, and test coverage that validates builtin target strings.

## Risks
The main risk is drift across consumers. If feature enums, option strings, or supported attribute names change without updating this file, builtin dispatch and tests will disagree.

## Test/Build Signals
The comment itself points to a test integration path: `gcc.target/i386/builtin_target.c` mirrors the table as assertions. Driver and builtin CPU-support tests are the main runtime signals.
