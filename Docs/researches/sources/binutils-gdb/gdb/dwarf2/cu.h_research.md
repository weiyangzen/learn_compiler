# Research: sources/binutils-gdb/gdb/dwarf2/cu.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cu.h`
Purpose: declares the full per-CU decoding state used during DWARF expansion. Important symbols/config: `dwarf2_cu` fields for `header`, `base_address`, `language_defn`, dependency tracking, DIE hash, line header ownership, DWO linkage (`dwo_unit`, base attributes), producer-quirk bitfields, and various delayed-processing lists (`method_list`, `rust_unions`). Public helpers include `start_compunit_symtab`, `addr_type`, `mark`, `find_die`, producer query methods, and line/symtab creation helpers. Dependencies: buildsym, unit headers, language support, DIE definitions, line-header support, unordered containers. Integration role: shared mutable state across type reading, symbol reading, location decoding, and split-DWARF handling. Risks: many fields are optional/phase-dependent; users must respect invariants such as builder lifetime, DWO “single active CU” model, and cached producer flags only after `set_producer`. Study notes: `gnu_ranges_base`, `rnglists_base`, `loclist_base`, and `str_offsets_base` encode DWARF version/split-unit compatibility subtleties that propagate into attribute decoding elsewhere.
