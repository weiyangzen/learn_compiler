# Research: sources/binutils-gdb/include/opcode/tic6x.h

Source group: `group-000490-e6c7e08e5ed8`
Grouped report: `Docs/researches/groups/group-000490-e6c7e08e5ed8_research.md`

## `sources/binutils-gdb/include/opcode/tic6x.h`
- Purpose: core schema for TI C6X instruction description. It defines the field model, instruction format model, operand model, encoding methods, opcode entries, control-register metadata, and fetch-packet header decoding state.
- Important symbols: `tic6x_insn_field_id`, `tic6x_insn_format`, `tic6x_fixed_field`, `tic6x_operand_info`, `tic6x_coding_field`, `tic6x_opcode`, and `tic6x_fetch_packet_header`. ISA gating uses `TIC6X_INSN_C62X` through `TIC6X_INSN_C674X`; behavioral metadata uses `TIC6X_FLAG_*`, including compact-instruction flags like `TIC6X_FLAG_INSN16_SPRED` and `TIC6X_FLAG_INSN16_MEM_MODE(...)`.
- Dependencies: includes `bfd.h` and `symcat.h`; imports generated lists from `tic6x-insn-formats.h`, `tic6x-control-registers.h`, and `tic6x-opcode-table.h` to synthesize enums and declare `tic6x_insn_format_table`, `tic6x_ctrl_table`, and `tic6x_opcode_table`.
- Integration role: this header is the ABI between C6X assembler/disassembler logic and the declarative opcode data. The comment blocks explain semantic contracts, e.g. how predicates and parallel bits are handled outside `variable_fields`, and special-cycle behavior for some operands.
- Risks: many fixed upper bounds (`TIC6X_MAX_*`) constrain table shape and must stay aligned with generated data. Flags are densely packed and mix generic, ISA, compact-format, and preference semantics into one integer, so downstream code must mask carefully.
- Study notes: the most useful mental model is “format + fixed fields + operand descriptors + coding fields.” `format` tells where bits live, `fixed_fields` constrain opcode identity, `operand_info` describes syntax/dataflow, and `variable_fields` map parsed operands into encoded fields.
