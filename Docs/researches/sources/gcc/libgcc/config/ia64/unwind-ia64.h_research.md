# Research: sources/gcc/libgcc/config/ia64/unwind-ia64.h

## Purpose
Defines the shared IA-64 unwind table record shape, machine-word typedefs, unwind-header bit extraction macros, and the hidden `_Unwind_FindTableEntry` interface used by the main unwinder.

## Important APIs/Data Structures
Important items are `unw_word`, `unw_sword`, `struct unw_table_entry`, and the header access macros `UNW_VER`, `UNW_FLAG_MASK`, `UNW_FLAG_OSMASK`, `UNW_FLAG_EHANDLER`, `UNW_FLAG_UHANDLER`, and `UNW_LENGTH`.

## Control Flow
There is no runtime algorithm here. The header standardizes how platform-specific table-discovery code reports a matching unwind entry and how unwind-header fields are decoded by `unwind-ia64.c`.

## Dependencies
Depends on the active ABI choice for `long` width, with a VMS-specific override to force 64-bit word types, and on the surrounding unwinder build not using SJLJ exceptions when header bits are needed.

## Integration Points
Integrated across Linux, VMS, and core IA-64 unwind sources as the shared contract for unwind-table lookup and interpretation.

## Risks
Because this header fixes the fundamental table-entry ABI, any mismatch in word size or flag masks would corrupt every downstream unwind-table computation.

## Test/Build Signals
Build signals are cross-file consistency between platform lookup files and `unwind-ia64.c`. Runtime validation comes from accurate table lookups and header-bit interpretation during unwinding.
