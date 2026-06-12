# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin_target.c

## Purpose
This is a runtime regression test for the i386 backend or headers. It executes the compiled program and uses assertions, `abort`, or comparison helpers to validate the targeted x86 behavior directly.

## Important APIs/Data Structures
- Functions defined: `check_features`, `check_detailed`, `quick_check`, `main`
- Builtins/intrinsics touched: `__builtin_cpu_is`, `__builtin_cpu_supports`, `__builtin_cpu_init`
- Preprocessor surface: `CHECK___builtin_cpu_is`, `CHECK___builtin_cpu_supports`, `gcc_assert`, `gcc_unreachable`, `inline`, `has_feature`, `ISA_NAMES_TABLE_START`, `ISA_NAMES_TABLE_END`, `ISA_NAMES_TABLE_ENTRY`
- Key data structures: arrays `cpu_features2[SIZE_OF_CPU_FEATURES]`; structs `__processor_model`, `__processor_model2`
- Included files: `assert.h`, `stdlib.h`, `cpuid.h`, `../../../common/config/i386/i386-cpuinfo.h`, `../../../common/config/i386/cpuinfo.h`, `../../../common/config/i386/i386-isas.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `__builtin_cpu_init`, `quick_check`, `check_detailed` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `assert.h`, `stdlib.h`, `cpuid.h`, `../../../common/config/i386/i386-cpuinfo.h`, `../../../common/config/i386/cpuinfo.h`, `../../../common/config/i386/i386-isas.h`
- Key macros/config: `CHECK___builtin_cpu_is`, `CHECK___builtin_cpu_supports`, `gcc_assert`, `gcc_unreachable`, `inline`, `has_feature`, `ISA_NAMES_TABLE_START`, `ISA_NAMES_TABLE_END`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `__builtin_cpu_is`, `__builtin_cpu_supports`, `__builtin_cpu_init`, coupling the test to backend builtin or intrinsic support.
- CPU-feature discovery paths tie the test to target feature tables and the libgcc/runtime view of x86 capabilities.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
