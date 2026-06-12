# Research: sources/gcc/libgcc/unwind-dw2-fde.h

## Purpose
This header defines the core data contracts for DWARF FDE discovery: registered object records, base-address outputs, raw CIE/FDE layout, and the registration/lookup API exported by libgcc.

## Important APIs/Data Structures
- `struct fde_vector` stores sorted FDE pointer arrays and the original registration key.
- `struct object` is the central registration record, carrying raw source pointers, sorting state, encoding flags, `pc_begin`, and text/data bases.
- `struct old_object` preserves the legacy layout expected by older callers.
- `struct dwarf_eh_bases` carries `tbase`, `dbase`, and `func` back to the unwinder.
- `struct dwarf_cie`, `struct dwarf_fde`, `get_cie`, `next_fde`, `last_fde`, and `_Unwind_Find_FDE` define the raw FDE navigation interface.

## Control Flow
- The header itself has no runtime algorithm, but it shapes how `unwind-dw2-fde.c` registers frame sources, sorts them, and walks FDE streams.
- Inline helpers let callers move from an FDE to its owning CIE or next sibling FDE without extra decoding code.

## Dependencies
- Depends on target visibility macros and GCC mode attributes.
- Uses type aliases (`uword`, `sword`, `uaddr`, `saddr`, `ubyte`) tailored to packed DWARF layout.

## Integration Points
- Shared by the FDE lookup implementation, compatibility wrappers, and the main DWARF unwinder.
- `struct dwarf_eh_bases` is the bridge between metadata lookup and frame-state decoding in `unwind-dw2.c`.

## Risks
- Layout accuracy matters: these structs model packed on-disk unwind records, so any ABI drift would corrupt decoding.
- `struct object` contains packed bitfields and unions that are touched by concurrent code in the fast path.

## Test/Build Signals
- Correct builds should preserve packed/aligned structure assumptions across supported targets.
- A practical validation signal is successful FDE lookup and CIE traversal in registration and shared-library unwind tests.
