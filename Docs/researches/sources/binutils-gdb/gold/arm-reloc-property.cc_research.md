# Research: sources/binutils-gdb/gold/arm-reloc-property.cc

Source group: `group-000429-b1fd0734bf00`
Grouped report: `Docs/researches/groups/group-000429-b1fd0734bf00_research.md`

## `sources/binutils-gdb/gold/arm-reloc-property.cc`
- Purpose: builds and interprets metadata for ARM relocation kinds, including relocation size/alignment, semantic flags, relative-address bases, and user-facing error naming.
- Important symbols/logic: `Arm_reloc_property::Tree_node::make_tree` parses S-expression strings into a small tree. `Arm_reloc_property` constructor derives static facts from relocation class/type and then pattern-matches the parsed relocation operation to set flags like `uses_thumb_bit_`, `uses_addend_`, `uses_got_entry_`, `uses_symbol_base_`, `uses_symbol_`, and `relative_address_base_`. `Arm_reloc_property_table` constructs the full table by macro-expanding `arm-reloc.def`.
- Dependencies: relies on `elfcpp::R_ARM_*` relocation codes, `arm-reloc.def` as the data source, and the public declarations in `arm-reloc-property.h`. `arm.h` is included but not exercised visibly in this snippet.
- Integration role: this is a data-driven description layer for ARM relocation handling. Other ARM backend code can query the table instead of hardcoding per-relocation properties.
- Risks: the operation parser is intentionally simple and assumes tokenization by spaces with parenthesis tokens already isolated. The constructor uses `gold_assert` heavily, so malformed or unexpected operation strings are fatal in checked builds. Table entries are heap-allocated and never freed here, implying process-lifetime ownership.
- Study notes: the interesting design choice is two-stage parsing: C++ operator overloads produce S-expressions, then a tiny parser reconstructs trees for semantic inspection. That keeps `arm-reloc.def` compact while avoiding a full expression parser.
