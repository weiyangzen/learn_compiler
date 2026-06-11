# Research: sources/binutils-gdb/sim/igen/gen.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/gen.h`
- Purpose: defines the generator’s in-memory IR for decode paths, expanded opcode bits, instruction lists, and generated tables, plus shared generator helper declarations.
- Important symbols: `opcode_field`, `opcode_bits`, `insn_opcodes`, `insn_list`, `gen_entry`, `gen_list`, `gen_table`, `gen_entry_handler`, `function_decl_type`, `lf_function_name_prefixes`.
- Dependencies/config: references parser-layer types from `ld-insn.h` and `ld-decode.h`, and declares naming/signature helpers implemented in `igen.c`.
- Integration role: shared contract across all generator phases.
- Risks/study notes: `gen_entry` serves simultaneously as table node and table entry, so fields like `opcode`, `entries`, `parent`, and `combined_parent` must be read in context.
