# Research: sources/gcc/gcc/config/i386/cross-stdarg.h

## Purpose
Defines cross-ABI varargs aliases for x86, giving both MS ABI and SysV ABI spellings for `va_list` operations even on non-x86_64 targets.

## Important APIs/Data Structures
- Builtin aliases `__builtin_ms_va_list`, `__builtin_sysv_va_list`
- Macro helpers `__ms_va_start`, `__sysv_va_end`, etc.
- Typedefs `__gnuc_sysv_va_list`, `sysv_va_list`, `__gnuc_ms_va_list`, `ms_va_list`

## Control Flow
The file conditionally aliases the MS and SysV builtins to the generic builtin varargs operations on non-`__x86_64__` targets, then defines stable macro and typedef names exposed to users.

## Dependencies
Depends on compiler builtin varargs support and surrounding headers that include this file when cross-ABI varargs are needed.

## Integration Points
This header is part of GCC's ABI-support surface for x86 targets that can interoperate between SysV and MS calling conventions. It feeds system headers and user code relying on explicit ABI varargs types.

## Risks
Cross-ABI varargs are fragile by definition. If builtin aliasing stops matching backend ABI behavior, callers can corrupt argument access. Include guards around typedef names must also stay compatible with libc headers.

## Test/Build Signals
Compile tests should verify typedef visibility and macro expansion under both x86_64 and non-x86_64 targets. ABI tests using `ms_abi` and `sysv_abi` varargs functions provide stronger validation.
