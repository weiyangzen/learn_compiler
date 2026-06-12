# Research: sources/gcc/gcc/config/v850/rtems.h

## Purpose
This header customizes the V850 ELF target for RTEMS. It adds RTEMS preprocessor identity and normalizes certain `-m` CPU options so they map onto the multilib layout expected by the V850 RTEMS toolchain.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines `__rtems__` and asserts `system=rtems`.
- `ASM_SPEC` rewrites `-mv850es` and `-mv850e1` into `-mv850e`, passes through other `-mv*` forms, and preserves `-m8byte-align` and `-mgcc-abi`.
- `RTEMS_STARTFILE_SPEC` and `RTEMS_ENDFILE_SPEC` are defined as empty strings.
- No local functions or structs are introduced.

## Control Flow
The header’s behavior is all in driver-spec string expansion. During command-line processing, the assembler spec normalizes CPU spellings before the assembler sees them. The explicit rewrites ensure `mv850es` and `mv850e1` collapse onto the `mv850e` multilib variant; otherwise explicit `mv*` arguments are forwarded.

## Dependencies
- Depends on GCC driver spec processing and on V850 target machinery that includes this file in the right layer.
- Assumes multilib matching is defined around `mv850e`.

## Integration Points
- Frontends see the RTEMS identity through predefined macros.
- Driver integration is the key point: this fragment ensures option spelling and multilib selection stay aligned for RTEMS builds on V850.
- Empty start/end file specs suggest RTEMS startup file handling is either elsewhere or intentionally omitted from this layer.

## Risks
- Driver spec mistakes here would produce wrong multilib selection rather than obvious compile errors.
- The option-rewrite policy is narrow and target-specific; extending V850 CPU names without updating this file could create mismatches between accepted options and actual library layouts.

## Test/Build Signals
- The strongest signal is the assembler command line for RTEMS V850 builds, especially with `-mv850es` and `-mv850e1`.
- Multilib selection tests should confirm those options resolve to the same runtime library set as `-mv850e`.
- Preprocessor tests should confirm `__rtems__` and `system=rtems` are visible.
