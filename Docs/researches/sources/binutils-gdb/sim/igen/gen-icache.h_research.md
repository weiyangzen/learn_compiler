# Research: sources/binutils-gdb/sim/igen/gen-icache.h

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/igen/gen-icache.h`
- Purpose: declarations for icache code-generation helpers.
- Important symbols/config: defines `icache_decl_type` (`declare_variables`, `define_variables`, `undef_variables`) and `icache_body_type` bitflags controlling whether values come from icache, go into icache, both, or bypass icache entirely.
- Dependencies: relies on generator types like `insn_entry`, `opcode_bits`, `insn_opcodes`, `cache_entry`, and `function_entry_handler`.
- Integration role: shared contract for icache-structure emission, icache body emission, decode helper declarations/definitions, and internal icache support functions.
- Risks: `icache_body_type` mixes bitflag and enum-style usage; callers must respect intended combinations like `both_values_and_icache`.
- Study notes: this header gives the vocabulary needed to read `gen-icache.c`; the names map directly onto the generator’s extraction/fill phases.
