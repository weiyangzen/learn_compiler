# Research: sources/elfutils/libdw/dwarf_getlocation.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getlocation.c`
This is the main location-expression and loclist engine. Major responsibilities: validating location-capable attributes (`attr_ok`), synthesizing constant `DW_AT_data_member_location` offsets, interning expression blocks into cached `Dwarf_Op` arrays (`__libdw_intern_expression`), reading `.debug_loc`/`.debug_loclists`, caching `DW_OP_implicit_value` payloads, and exposing `dwarf_getlocation`, `dwarf_getlocation_addr`, `dwarf_getlocations`, and `dwarf_getlocation_implicit_value`. It depends heavily on CU metadata, split-unit lookups, section readers, search trees, and DWARF version/form rules; the main risks are malformed op streams, cross-section base-offset math, fake CUs for special forms, and concurrency correctness around per-CU caches.
