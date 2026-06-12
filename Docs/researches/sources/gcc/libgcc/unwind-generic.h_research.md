# Research: sources/gcc/libgcc/unwind-generic.h

## Purpose
This header exposes the generic libgcc unwind ABI: reason codes, exception object layout, unwind actions, context accessors, personality routine types, and alternate SJLJ/SEH-facing entry points. It is the public contract most of the other unwind sources implement.

## Important APIs/Data Structures
- Scalar ABI types: `_Unwind_Word`, `_Unwind_Sword`, `_Unwind_Ptr`, `_Unwind_Internal_Ptr`, and `_Unwind_Exception_Class`.
- `_Unwind_Reason_Code` enumerates unwind outcomes such as `_URC_HANDLER_FOUND`, `_URC_INSTALL_CONTEXT`, and `_URC_END_OF_STACK`.
- `struct _Unwind_Exception` is the cross-language exception header prefix.
- Function-pointer types: `_Unwind_Stop_Fn`, `_Unwind_Trace_Fn`, and `_Unwind_Personality_Fn`.
- Declares the full `_Unwind_*` API surface plus SJLJ alternatives and SEH-specific `_GCC_specific_handler`.

## Control Flow
- The header contains very little runtime logic; most entries are declarations.
- Inline IA-64 helpers implement `_Unwind_GetDataRelBase` and `_Unwind_GetTextRelBase` in terms of target register access.
- The rest of the file defines the ABI that `unwind-dw2.c`, `unwind-sjlj.c`, `unwind-seh.c`, and personality routines must satisfy.

## Dependencies
- Includes `<windows.h>` only for SEH-specific builds.
- Uses GCC mode attributes and alignment attributes heavily.

## Integration Points
- Included indirectly as `unwind.h` by nearly every source in this work item.
- Bridges language runtimes, core unwinder implementations, and platform exception interop.

## Risks
- Any change here is ABI-sensitive because it affects exported symbols and exception object layout.
- The file intentionally mixes generic declarations with target-conditioned details like IA-64 and SEH, so portability regressions can show up through preprocessor interactions.

## Test/Build Signals
- The strongest signal is broad build success across DWARF, SJLJ, SEH, and IA-64-style configurations.
- ABI tests should verify exception object layout, symbol presence, and correct reason-code propagation.
