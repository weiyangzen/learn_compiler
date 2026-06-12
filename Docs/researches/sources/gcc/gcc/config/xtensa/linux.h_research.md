# Research: sources/gcc/gcc/config/xtensa/linux.h

## Purpose
This header specializes Xtensa for GNU/Linux. It sets target builtins, type sizes, assembler and linker specs, dynamic linker selection, PIC policy, and executable-stack signaling.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` delegating to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `SUBTARGET_CPP_SPEC`, `ASM_SPEC`, and `LINK_SPEC`.
- `GLIBC_DYNAMIC_LINKER "/lib/ld.so.1"`.
- `XTENSA_ALWAYS_PIC 1`.
- `TARGET_ASM_FILE_END file_end_indicate_exec_stack`.

## Control flow
There is no C runtime logic here; behavior is encoded in specs. `LINK_SPEC` branches between shared, dynamic, static-pie, and static link modes while forwarding ABI switches. The always-PIC policy is later consumed by `xtensa_option_override()` in `xtensa.cc`.

## Dependencies
It depends on GNU user target macros and on `xtensa.cc` honoring `XTENSA_ALWAYS_PIC`. Linux-specific executable-stack marking comes from the generic `file_end_indicate_exec_stack` hook.

## Integration points
This header composes with the common Xtensa backend and drives preprocessing, assembly options, and final linking for Linux multilibs. The PIC default directly affects option normalization in the backend.

## Risks
Because PIC is forced, any backend feature combination that cannot support PIC becomes a user-facing error path. Dynamic-linker and static-pie details are ABI-sensitive and can drift if the Linux runtime contract changes.

## Test/build signals
Driver tests for shared, static, and static-pie links are appropriate. Compile tests can verify `_REENTRANT` and `_POSIX_SOURCE` builtins, while link command dumps confirm `/lib/ld.so.1` and ABI option forwarding.
