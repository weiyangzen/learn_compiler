# Research: sources/gcc/gcc/config/sh/vxworks.h

## Purpose
This header adapts the SH target to the VxWorks runtime by replacing OS builtins, startup/link specs, library selection, and option validation rules that differ from bare-metal or ELF defaults.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS` and `SUBTARGET_CPP_SPEC` for VxWorks-specific predefined macros.
- `SUBTARGET_OVERRIDE_OPTIONS`, which rejects unsupported `-mrelax` combinations except RTP PIC.
- Spec overrides for `SUBTARGET_LINK_EMUL_SUFFIX`, `LIB_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `MULTILIB_DEFAULTS`, and `FUNCTION_PROFILER`.
- Reused VxWorks helper macros such as `VXWORKS_OS_CPP_BUILTINS`, `VXWORKS_OVERRIDE_OPTIONS`, and `VXWORKS_*_SPEC`.

## Control Flow
Most behavior happens during option processing and driver spec expansion. `SUBTARGET_OVERRIDE_OPTIONS` runs during target option finalization, applying generic VxWorks overrides and then enforcing the relaxation restriction based on RTP/PIC state. The remaining macros redirect preprocessing, assembling, linking, and profiling hooks to VxWorks-specific implementations.

## Dependencies
The file depends on SH base macros from `sh.h` and on the generic VxWorks configuration support that supplies `VXWORKS_*` macros and helper hooks. It also assumes SH relaxation semantics where kernel loaders cannot process certain relocations.

## Integration Points
This is an OS overlay header chosen by the configured SH VxWorks target. It affects driver behavior, builtin macro exposure, startup file selection, and generated profiling stubs without replacing the core SH backend.

## Risks
The main correctness risk is option-policy drift: the relaxation restriction is narrow and tied to loader behavior, so changes in VxWorks link/load semantics would require coordinated updates. As with other spec-driven overlays, breakage often appears only at link or load time.

## Test/Build Signals
Useful signals include preprocessing tests for VxWorks macros, option tests proving `-mrelax` is rejected outside RTP PIC, and link tests confirming the VxWorks startup, endfile, and library specs are selected. Compiler builds also verify that the expected VxWorks macro layer is available.
