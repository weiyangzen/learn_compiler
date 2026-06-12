# Research: sources/gcc/gcc/config/lynx.h

## Purpose
Provides target-independent LynxOS defaults that per-target `lynx.h` files can inherit or override. The file mainly defines GCC driver specs for preprocessing, libraries, linking, and start/end files, plus a few ABI and assembler defaults.

## Important APIs/Data Structures
- `EXTRA_OS_LYNX_SPECS`, `SUBTARGET_EXTRA_SPECS`: spec table entries exposed to the GCC driver.
- `CPP_OS_LYNX_SPEC`, `LIB_OS_LYNX_SPEC`, `LINK_OS_LYNX_SPEC`, `STARTFILE_OS_LYNX_SPEC`, `ENDFILE_OS_LYNX_SPEC`: string-spec fragments that encode LynxOS command-line behavior.
- Type macros: `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`.
- `ASM_OUTPUT_ALIGN(FILE, LOG)`: emits `.balign`.
- `TARGET_POSIX_IO`: marks POSIX I/O expectations.

## Control Flow
There is no executable C logic. Control flow is driven by GCC spec-string expansion:
- frontend preprocessing expands `CPP_SPEC` into `%(cpp_cpu) %(cpp_os_lynx)`;
- linking expands `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`;
- conditionals inside the spec strings reject invalid option mixes like `-mthreads` with `-mlegacy-threads`, and choose static vs shared defaults.

## Dependencies
- Relies on GCC driver spec processing and target-provided `%(... )` spec fragments.
- Assumes target headers may predefine or undefine LynxOS spec macros before inclusion.
- Uses GCC-wide macros like `BITS_PER_WORD`.

## Integration Points
- Included by target-specific LynxOS configurations under `gcc/config/<target>/`.
- Affects driver invocations, startup object selection, predefined macros, and library search paths.
- `ASM_OUTPUT_ALIGN` integrates with assembly emission for targets using GAS-style `.balign`.

## Risks
- Spec strings are brittle: small formatting mistakes silently change driver behavior.
- Threading mode flags alter both preprocessor symbols and library/link paths, so mismatches can create ABI or runtime issues.
- The default static-link preference for executables is policy-heavy and can surprise consumers expecting shared-by-default behavior.

## Test/Build Signals
- Build-time signals are mostly indirect: successful preprocessing/linking on LynxOS targets and correct startup object selection.
- Good validation points are driver `-dumpspecs` inspection, compile/link tests with `-mthreads`, `-mlegacy-threads`, `-shared`, `-static`, and assembly output that confirms `.balign`.
