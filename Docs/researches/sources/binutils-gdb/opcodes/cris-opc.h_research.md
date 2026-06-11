# Research: sources/binutils-gdb/opcodes/cris-opc.h

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cris-opc.h`
- Purpose: Generated CGEN instruction-opcode header for CRIS. It defines the generated instruction id enum and the extracted-field struct used by CGEN encode/decode paths.
- Important symbols: `CGEN_INSN_TYPE` enumerates every generated instruction form, `MAX_INSNS` fixes the table size, and `struct cgen_fields` names every extractable instruction field (`f_operand1`, `f_size`, `f_opcode`, `f_disp9`, etc.). `CGEN_INIT_*` macros are empty hooks for parser/inserter/extractor/printer setup.
- Dependencies: paired with `cris-desc.c` and the CGEN framework rather than the handwritten `cris_opcodes[]` table.
- Integration role: this header gives generated code a stable enum/index contract so `cris_cgen_insn_table` entries, operand extractors, and printers all speak the same instruction numbering and field layout.
- Risks: generated ABI surface; enum order must exactly match generated tables and any external serialized assumptions. It is easy to confuse this with handwritten `opcode/cris.h`, but the two serve different decoder stacks.
- Study notes: `struct cgen_fields` is the concrete payload generic CGEN code fills during extract/insert. When studying the generated path, this header is the quickest map from field names in `cris-desc.c` to typed storage.
