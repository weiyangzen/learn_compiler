# Research: sources/gcc/libgcc/config/ia64/fde-vms.c

## Purpose
Provides the OpenVMS implementation of `_Unwind_FindTableEntry`, including logic that intentionally forces fallback unwinding for dispatcher and bottom-of-stack frames that standard unwind descriptors cannot handle safely.

## Important APIs/Data Structures
Uses `vms_unw_table_entry`, `ossddef`, `UNW_IVMS_MODE`, `force_fallback_processing_for`, and `_Unwind_FindTableEntry`. It inspects the VMS OS-specific data region attached to unwind metadata.

## Control Flow
The helper asks the VMS runtime for unwind-entry info with `SYS$GET_UNWIND_ENTRY_INFO`. If there is no unwind info, or if the OSSD flags mark an exception frame, base frame, or bottom-of-stack frame, it returns null so fallback processing can run. Otherwise it copies the returned offsets and GP value into the generic libgcc unwind-table shape.

## Dependencies
Depends on VMS system headers, `SYS$GET_UNWIND_ENTRY_INFO`, and `unwind-ia64.h`. Optional debug traces are controlled by `EH_DEBUG`.

## Integration Points
Integrated with the IA-64 unwinder as the VMS-specific metadata lookup path. Its deliberate null returns are part of the contract with `vms-unwind.h`.

## Risks
The code is sensitive to VMS OSSD layout and the meaning of mode bits in unwind headers. If VMS metadata encoding changes, libgcc might miss required fallback cases or incorrectly discard valid unwind entries.

## Test/Build Signals
Build signals are availability of the VMS headers and system calls. Runtime signals come from correct unwinding through ordinary frames while dispatcher and bottom-of-stack cases transfer to fallback logic.
