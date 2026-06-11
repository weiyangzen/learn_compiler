# Research: sources/binutils-gdb/gdb/dwarf2/loc.h

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/loc.h`
- Purpose: private DWARF location API shared inside the DWARF reader, declaring baton layouts, evaluation helpers, frame-base lookup, synthetic-pointer support, call-site chain lookup, and compiler/property helpers.
- Important symbols/configuration: `dwarf2_locexpr_baton`, `dwarf2_field_location_baton`, `dwarf2_loclist_baton`, `dwarf2_property_baton`, `property_addr_info`, `call_site_chain`; exported globals `entry_values_debug`; exported ops tables `dwarf2_locexpr_funcs`, `dwarf2_loclist_funcs`, `dwarf2_block_frame_base_*_funcs`.
- Dependencies: includes `gdbtypes.h`, `dwarf2/attribute.h`, `dwarf2/expr.h`; types here are consumed by DWARF readers, symbol machinery, and dynamic-property resolution.
- Integration role: defines the ABI between DWARF DIE decoding and later symbol evaluation. Batons are stored as `SYMBOL_LOCATION_BATON` payloads for computed symbols.
- Risks: baton fields are raw pointers into section buffers, so lifetime assumptions are critical; the union in `dwarf2_property_baton` depends on caller knowing the property kind; conditional `DWARF_FORMAT_AVAILABLE` changes functionality at compile time.
- Study notes: map each struct here to the implementation in `loc.c`; `is_reference` and `is_field_location` are especially important semantic flags.
