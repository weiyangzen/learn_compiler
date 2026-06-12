# Research: sources/gcc/gcc/config/rs6000/eabisim.h

## Purpose
This header adapts the embedded ELF configuration for simulated PowerPC systems, making simulator-oriented libraries, startup files, and preprocessor macros the defaults.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` adds both `__embedded__` and `__simulator__` and asserts `system=embedded` plus `system=simulator`.
- `LIB_DEFAULT_SPEC`, `STARTFILE_DEFAULT_SPEC`, `ENDFILE_DEFAULT_SPEC`, `LINK_START_DEFAULT_SPEC`, and `LINK_OS_DEFAULT_SPEC` are all redirected to simulator-specific spec variables such as `%(lib_sim)` and `%(startfile_sim)`.

## Control Flow
No runtime logic is present. The file changes driver defaults so that, absent explicit overrides, the simulator's library and startup fragments are selected and the preprocessor identifies the build as simulator-targeted.

## Dependencies
- Shared SYSV builtin hook `TARGET_OS_SYSV_CPP_BUILTINS()`.
- Driver spec variables like `lib_sim`, `startfile_sim`, `endfile_sim`, `link_start_sim`, and `link_os_sim`, which must be provided elsewhere in the target stack.

## Integration Points
This fragment plugs into embedded simulator targets, shifting both the preprocessor environment and the link/startup defaults away from hardware runtime conventions toward simulator ones.

## Risks
- The file assumes simulator-specific spec variables exist; missing definitions elsewhere will fail later in driver expansion.
- Simulator defaults are broad and can accidentally leak into real-hardware builds if the wrong config fragment is selected.

## Test/Build Signals
Signals are presence of `__simulator__` in predefined macros and driver output showing simulator startup objects and libraries by default.
