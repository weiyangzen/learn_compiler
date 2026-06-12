# Research: sources/gcc/gcc/config/rs6000/aix71.h

## Purpose
This header specializes the base AIX configuration for AIX 7.1. It chooses default CPUs and assembler modes, sets version-specific predefined macros, and wires 32/64-bit multilib specs, startup files, and linker behavior for that OS release.

## Important APIs/Data Structures
- `SUBTARGET_OVERRIDE_OPTIONS` validates and repairs option combinations such as `-maix64`, `-msoft-float` with 128-bit long double, minimal TOC with `-mcmodel`, and GNU Go on 32-bit AIX.
- Assembler and driver spec fragments: `ASM_SPEC32`, `ASM_SPEC64`, `ASM_CPU_SPEC`, `CPP_SPEC*`, `LIB_SPEC*`, `LINK_SPEC*`, and `STARTFILE_SPEC`.
- Defaults and version markers: `TARGET_DEFAULT`, `PROCESSOR_DEFAULT`, `PROCESSOR_DEFAULT64`, `ASM_DEFAULT_SPEC`, and `TARGET_OS_CPP_BUILTINS()` defining `_AIX71`.
- ABI-visible types: `PTRDIFF_TYPE`, `WCHAR_TYPE`, and `WCHAR_TYPE_SIZE`.
- `SUBTARGET_EXTRA_SPECS` exports the spec fragments for the driver.

## Control Flow
`SUBTARGET_OVERRIDE_OPTIONS` is the main control path. It checks incompatible option combinations, forces `POWERPC64` when 64-bit AIX is requested, downgrades unsupported `CMODEL_MEDIUM` to `CMODEL_LARGE`, disables VSX/AltiVec for 32-bit Go, and defaults DWARF to version 4. The spec strings then branch on `maix32` versus `maix64`, `pthread`, `shared`, profiling, and `mlong-double-128` to choose startup objects and libraries.

## Dependencies
- Base AIX configuration from `aix.h`.
- RS/6000 option state such as `rs6000_isa_flags`, `rs6000_current_cmodel`, `TARGET_64BIT`, `TARGET_POWERPC64`, and `OPTION_SET_P`.
- `rs6000-cpus.def` for CPU name enumeration.
- GCC language hooks via `lang_hooks.name`.

## Integration Points
This file sits above `aix.h` in the AIX 7.1 target stack and drives the user-visible defaults for `-maix32`/`-maix64`, CPU selection, assembler flags, and startup-file choice. The driver and option-override code both consume it heavily.

## Risks
- The file duplicates large spec matrices; inconsistencies between `ASM_CPU_SPEC` and `driver-rs6000.cc`'s native CPU table would cause `-mcpu=native` mismatches.
- Option repair in `SUBTARGET_OVERRIDE_OPTIONS` is ABI-sensitive, especially around TOC model selection and long-double mode.
- Startup-file and library selection is deeply conditional; regressions tend to appear only at link or runtime.

## Test/Build Signals
Signals include successful AIX 7.1 target builds, correct `_AIX71` and `__64BIT__` macro emission, proper `-maix32`/`-maix64` spec expansion, warnings/errors for incompatible options, and expected startup objects in link lines.
