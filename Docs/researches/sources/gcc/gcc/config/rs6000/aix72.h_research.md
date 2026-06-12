# Research: sources/gcc/gcc/config/rs6000/aix72.h

## Purpose
This header updates the AIX target layer for AIX 7.2. It preserves the same overall structure as `aix71.h` while moving the default ISA baseline and predefined OS marker forward to the 7.2 toolchain/runtime environment.

## Important APIs/Data Structures
- `SUBTARGET_OVERRIDE_OPTIONS` performs the same option validation and repair work as the 7.1 header.
- `TARGET_DEFAULT` switches the default ISA baseline to `ISA_2_6_MASKS_SERVER`, with optional `RS6000_BI_ARCH` 64-bit defaults.
- `TARGET_OS_CPP_BUILTINS()` adds `_AIX72`.
- `ASM_DEFAULT_SPEC` changes the default assembler CPU tuning to `-mpwr7`.
- The same spec fragment families (`ASM_SPEC*`, `CPP_SPEC*`, `LIB_SPEC*`, `LINK_SPEC*`, `STARTFILE_SPEC`) are exported through `SUBTARGET_EXTRA_SPECS`.

## Control Flow
Control flow is concentrated in `SUBTARGET_OVERRIDE_OPTIONS` and in the driver spec language. The override macro normalizes illegal or unsupported combinations, and the specs branch on `maix32`, `maix64`, `pthread`, `shared`, profiling, and `mlong-double-128` to emit the final tool invocation.

## Dependencies
- Base AIX and RS/6000 option infrastructure from `aix.h`.
- `rs6000-cpus.def` and the same option-state globals used by `aix71.h`.
- Driver-side native CPU mapping, which must stay aligned with `ASM_CPU_SPEC`.

## Integration Points
This file is selected for AIX 7.2 targets and determines the default ISA/server mask, predefined version macros, and multilib spec behavior seen by the GCC driver, preprocessor, and linker invocation logic.

## Risks
- Like `aix71.h`, it relies on duplicated spec text that must stay synchronized with driver code and runtime file naming.
- The stronger default ISA baseline can change generated instructions for users who do not explicitly request an older CPU.
- Silent coercion of `CMODEL_MEDIUM` to `CMODEL_LARGE` can hide configuration surprises if not tested.

## Test/Build Signals
Useful signals are correct `_AIX72` predefined macros, expected default `-mpwr7` assembler behavior, working 32/64-bit multilib links, and stable option diagnostics for `-mcmodel`, `-msoft-float`, and GNU Go builds.
