# Research: sources/gcc/gcc/config/aarch64/aarch64-gnu.h

## Purpose
This header defines the GNU/Hurd-specific AArch64 target configuration. It specializes dynamic-linker selection, preprocessor thread defines, link specs, fast-math runtime object insertion, OS builtin registration, exec-stack finalization, symbol binding, and static stack-check capability.

## Important APIs/Data Structures
The file is macro-based. The main surfaces are `GNU_USER_DYNAMIC_LINKER`, `CPP_SPEC`, `GNU_TARGET_LINK_SPEC`, `CC1_SPEC`, `CC1PLUS_SPEC`, `LINK_SPEC`, `ENDFILE_SPEC`, `TARGET_OS_CPP_BUILTINS`, `TARGET_ASM_FILE_END`, `TARGET_BINDS_LOCAL_P`, and `STACK_CHECK_STATIC_BUILTIN`.

## Control Flow
All behavior is deferred to GCC’s spec interpreter and target hook usage. `GNU_TARGET_LINK_SPEC` conditionally adds `-Bstatic`, `-shared`, `-Bsymbolic`, dynamic-linker selection, static PIE handling, endianness flags, and the `-maarch64gnu...` emulation suffix. `LINK_SPEC` appends `AARCH64_ERRATA_LINK_SPEC`, while `CC1_SPEC` and `CC1PLUS_SPEC` forward compile-side errata handling.

## Dependencies
This header relies on GNU userland target support macros such as `GNU_USER_TARGET_ENDFILE_SPEC`, `GNU_USER_TARGET_OS_CPP_BUILTINS`, and `aarch64_file_end_indicate_exec_stack`. It also composes with `aarch64-errata.h` and generic AArch64 ELF configuration.

## Integration Points
It is the OS-specific layer for GNU/Hurd AArch64 targets and plugs into the GCC driver, preprocessor builtin setup, assembler file-finalization hooks, and link command construction.

## Risks
Spec-string complexity is the main maintenance hazard, especially around `-static-pie`, endianness, and ILP32 suffix handling in the dynamic linker name. The override of `TARGET_BINDS_LOCAL_P` suggests subtle ELF relocation behavior; regressions there are likely runtime/linker issues rather than compile-time failures.

## Test/Build Signals
Useful signals include driver tests for dynamic-linker selection, static PIE handling, endianness, and errata option propagation; preprocessing tests for `_REENTRANT`; and stack-check feature tests validating that static stack checking remains advertised on this target.
