# Research: sources/gcc/libgcc/unwind-compat.c

## Purpose
This file provides backward-compatibility wrappers that preserve libgcc’s exported `_Unwind_*` symbol versions while delegating actual work to libunwind when `USE_LIBUNWIND_EXCEPTIONS` is enabled.

## Important APIs/Data Structures
- Exports wrappers for `_Unwind_Backtrace`, `_Unwind_DeleteException`, `_Unwind_FindEnclosingFunction`, `_Unwind_ForcedUnwind`, `_Unwind_GetCFA`, `_Unwind_GetGR`, `_Unwind_GetIP`, `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, `_Unwind_RaiseException`, `_Unwind_Resume`, `_Unwind_Resume_or_Rethrow`, `_Unwind_SetGR`, and `_Unwind_SetIP`.
- `symver(...)` from `unwind-compat.h` binds each wrapper to a historical GCC symbol version such as `GCC_3.0` or `GCC_3.3`.

## Control Flow
- There is no local unwind algorithm here.
- Each function is a direct forwarder to the corresponding `__libunwind_*` entry point, preserving the libgcc ABI while outsourcing behavior.
- The only local adaptation is `_Unwind_GetIPInfo`, which synthesizes `ip_before_insn = 0` and then delegates to `__libunwind_Unwind_GetIP`.
- All code is compiled out unless both `USE_GAS_SYMVER` and `USE_LIBUNWIND_EXCEPTIONS` are defined.

## Dependencies
- Depends on libunwind-compatible external symbols being available at link time.
- Includes `unwind.h`, `unwind-dw2-fde.h`, and `unwind-compat.h` for the ABI and versioning/alias macros.

## Integration Points
- Used in shared-library configurations where libgcc wants legacy symbol names but libunwind owns the actual exception implementation.
- Works with linker symbol versioning rather than runtime dispatch tables.

## Risks
- ABI compatibility depends entirely on the delegated libunwind entry points matching libgcc’s calling conventions and semantics.
- `_Unwind_GetIPInfo` hardcodes `ip_before_insn = 0`, which may lose fidelity versus native unwinder implementations.
- Because the whole file is behind preprocessor guards, missing configuration macros silently remove these compatibility exports.

## Test/Build Signals
- Relevant only in builds enabling GAS symbol versioning plus libunwind exceptions.
- A useful validation signal is successful symbol-version inspection of the built shared object and runtime delegation of representative unwind calls.
