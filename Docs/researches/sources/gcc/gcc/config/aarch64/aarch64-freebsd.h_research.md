# Research: sources/gcc/gcc/config/aarch64/aarch64-freebsd.h

## Purpose
This header defines the FreeBSD-specific AArch64 target configuration. It customizes preprocessor specs, linker emulation, linker command fragments, fast-math runtime object handling, target builtins, exec-stack finalization, symbol binding policy, `wchar_t`, and profiling symbol names.

## Important APIs/Data Structures
The file is macro-only. Key outputs are `SUBTARGET_CPP_SPEC`, `TARGET_LINKER_EMULATION`, `SUBTARGET_EXTRA_LINK_SPEC`, `FBSD_TARGET_LINK_SPEC`, `LINK_SPEC`, `ENDFILE_SPEC`, `TARGET_OS_CPP_BUILTINS`, `TARGET_ASM_FILE_END`, `TARGET_BINDS_LOCAL_P`, `WCHAR_TYPE`, and `MCOUNT_NAME`. `CC1_SPEC` and `CC1PLUS_SPEC` forward `AARCH64_ERRATA_COMPILE_SPEC`.

## Control Flow
Behavior is expressed through GCC driver spec fragments. `TARGET_LINKER_EMULATION` switches between big-endian and little-endian emulation names. `FBSD_TARGET_LINK_SPEC` conditionally selects profiling notes, dynamic linker insertion, sharing/static flags, endianness flags, and the extra `-m...` emulation suffix. `LINK_SPEC` appends the shared AArch64 errata link fragment.

## Dependencies
The file depends on FreeBSD configuration macros and helpers such as `FBSD_CPP_SPEC`, `FBSD_LINK_PG_NOTE`, `FBSD_DYNAMIC_LINKER`, `FBSD_ENDFILE_SPEC`, `FBSD_TARGET_OS_CPP_BUILTINS`, and `file_end_indicate_exec_stack`. It also composes with `aarch64-errata.h`.

## Integration Points
This header layers FreeBSD policy on top of the generic AArch64 ELF target. It interacts with the GCC driver, target builtin setup, final assembly-file hooks, and linker invocation logic for the FreeBSD subtarget.

## Risks
Because it overrides several generic defaults, conflicts with upstream FreeBSD configuration changes are the primary risk. The comment on `TARGET_BINDS_LOCAL_P` shows that subtle dynamic-linking behavior is being tuned here; incorrect settings may only surface in non-PIE/shared-library edge cases.

## Test/Build Signals
Useful signals include FreeBSD-targeted driver tests for endianness, dynamic linker paths, shared/static links, and profiling flags; assembly-finalization tests for exec-stack notes; and ABI tests confirming `wchar_t` is `unsigned int` on this target.
