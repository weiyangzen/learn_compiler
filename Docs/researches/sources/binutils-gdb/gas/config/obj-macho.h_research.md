# Research: sources/binutils-gdb/gas/config/obj-macho.h

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/obj-macho.h`
Provides the Mach-O object-format wiring layer: enables `OBJ_MACH_O`, selects Mach-O BFD flavor, redirects assembler hooks (`obj_begin`, `obj_frob_label`, `obj_frob_symbol`, pre/post relax/output hooks, relocation finalization), and defines Mach-O-specific per-symbol/per-frag payload structs used for subsection tracking. It also supplies `S_SET_ALIGN` encoding into `n_desc`, disables generic section-symbol emission, and exposes helper predicates for relocation decisions. The main risk is that almost all Mach-O behavior is macro-coupled through this header, so changes here affect assembler control flow rather than local logic.
