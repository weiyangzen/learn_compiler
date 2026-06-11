# Research: sources/binutils-gdb/gold/arm-reloc-property.h

Source group: `group-000429-b1fd0734bf00`
Grouped report: `Docs/researches/groups/group-000429-b1fd0734bf00_research.md`

## `sources/binutils-gdb/gold/arm-reloc-property.h`
- Purpose: declares the ARM relocation property model and lookup table used by `gold`’s ARM backend.
- Important symbols: `Arm_reloc_property` exposes enums `Reloc_type`, `Reloc_class`, and `Relative_address_base`; getters for relocation metadata; and internal `Tree_node` parsing support. `Arm_reloc_property_table` provides `get_reloc_property`, `get_implemented_static_reloc_property`, and `reloc_name_in_error_message`. `Parse_expression` plus overloaded operators/functions (`+`, `-`, `|`, `B`, `DELTA_B`, `GOT`, `Module`, `PLT`) form the DSL consumed by `arm-reloc.def`.
- Dependencies: depends on `std::string`, `std::vector`, and the `gold_assert`/support environment from surrounding headers included elsewhere. Semantically tied to `elfcpp` relocation numbering and `arm-reloc.def`.
- Integration role: this header is the API surface between relocation definition data and ARM relocation consumers. It turns relocation definitions into queryable properties without exposing the parsing details to callers.
- Risks: bitfield flags compress state but make debugging layout/state less transparent. No destructor is declared for `Arm_reloc_property_table`, so table allocation appears intended to live for process duration. `Property_table_size` is fixed at 256, so correctness depends on ARM relocation codes staying within that range.
- Study notes: the DSL layer is worth understanding first; it explains why the `.def` file can encode relocation formulas with readable expressions instead of raw strings.
