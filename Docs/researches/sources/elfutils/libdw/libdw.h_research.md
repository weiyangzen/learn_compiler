# Research: sources/elfutils/libdw/libdw.h

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/libdw.h`
Purpose: public libdw ABI surface for DWARF session management, DIE/attribute access, ranges/lines/macros, CFI, split DWARF, and error handling. Important symbols/configuration: core opaque types (`Dwarf`, `Dwarf_CU`, `Dwarf_CFI`, `Dwarf_Frame`), public structs (`Dwarf_Die`, `Dwarf_Attribute`, `Dwarf_CIE`, `Dwarf_FDE`), sentinel macros, extensive API contracts, and optimized inline `dwarf_whatattr`/`dwarf_whatform`. Dependencies/integration: sits atop `libelf`/`gelf`; comments document semantic contracts that implementations in this subset must honor. Risks/study notes: ABI stability matters heavily here; several functions have nuanced return-value protocols and symbol-version caveats reflected later in `libdw.map`.
