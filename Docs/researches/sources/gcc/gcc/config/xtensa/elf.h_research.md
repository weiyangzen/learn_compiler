# Research: sources/gcc/gcc/config/xtensa/elf.h

## Purpose
This header defines the baseline Xtensa ELF simulator-style target configuration: type sizes, assembler and linker specs, default runtime libraries/startfiles, label syntax, and driver prefix initialization for `arch/`-scoped tool layouts.

## Important APIs/data structures
- Specs: `ASM_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`.
- Data-model macros: `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`.
- `TARGET_SECTION_TYPE_FLAGS xtensa_multibss_section_type_flags`.
- `GCC_DRIVER_HOST_INITIALIZATION`: constructs include/startfile search prefixes rooted at `$tooldir/arch`.

## Control flow
Most behavior is spec-driven. The runtime driver hook computes `tooldir`, normalizes it against `standard_exec_prefix` when relative, derives `archdir`, and appends library and include prefixes. Assembler and linker specs map `-m...` ABI and literal-pool options into the tool invocation.

## Dependencies
It depends on helper functions/macros such as `concat`, `IS_ABSOLUTE_PATH`, and `add_prefix`, and on `xtensa.cc` providing `xtensa_multibss_section_type_flags`. The specs assume simulator libraries like `-lsim` and `-lhandlers-sim` exist.

## Integration points
Architecture-independent Xtensa backend code in `xtensa.cc` relies on this header for OS/runtime defaults. The driver hook affects header and startfile discovery, while `LINK_SPEC` and `LIB_SPEC` shape final link commands.

## Risks
The assumed tool layout under `arch/` and the simulator library set are environment-specific; mismatches break builds late at link time. The label and `NO_DOT_IN_LABEL` choices also preserve compatibility with external tools such as VxWorks assemblers.

## Test/build signals
Driver `-print-search-dirs` or final-command tests are useful for the prefix logic. Link tests against simulator targets validate the startfile/library specs, and compile-only tests cover ABI option forwarding in `ASM_SPEC`.
