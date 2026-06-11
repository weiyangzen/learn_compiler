# Research: sources/binutils-gdb/opcodes/m32c-desc.h

Source group: `group-000558-7e71777408c5`
Grouped report: `Docs/researches/groups/group-000558-7e71777408c5_research.md`

## `sources/binutils-gdb/opcodes/m32c-desc.h`

Machine-generated CGEN descriptor header for the M32C target. Its purpose is to define the static taxonomy that the assembler/disassembler side uses: CPU families, ISA/machine variants, instruction-field IDs, hardware/register classes, operand IDs, instruction attributes, and the exported tables/keyword sets that other generated files consume.

Important symbols/configuration:
- `CGEN_ARCH m32c`, `CGEN_SYM(s)`: namespace glue for CGEN-generated code.
- Target shape constants: `CGEN_MIN_INSN_SIZE 1`, `CGEN_MAX_INSN_SIZE 10`, `CGEN_ACTUAL_MAX_SYNTAX_ELEMENTS 21`, `MAX_OPERAND_INSTANCES 8`.
- Variant selectors: `MACH_ATTR` (`MACH_BASE`, `MACH_M16C`, `MACH_M32C`) and `ISA_ATTR` (`ISA_M16C`, `ISA_M32C`).
- Attribute enums/macros for ifields, hardware, operands, and instructions (`CGEN_IFLD_ATTR`, `CGEN_HW_ATTR`, `CGEN_OPERAND_ATTR`, `CGEN_INSN_ATTR`) plus accessors like `CGEN_ATTR_CGEN_OPERAND_SIGNED_VALUE`.
- Large generated enums:
  - `IFIELD_TYPE`: bitfield extraction/layout identifiers.
  - `CGEN_HW_TYPE`: architectural resources and pseudo-hardware entries such as registers, flags, condition-code classes.
  - `CGEN_OPERAND_TYPE`: exhaustive operand namespace; `MAX_OPERANDS` is 902.
- Exported integration points: `m32c_cgen_ifld_table`, attribute tables, keyword tables like `m32c_cgen_opval_h_gr`, and `m32c_cgen_hw_table`.

Dependencies:
- Directly includes `opcode/cgen.h`, so all macro shapes and extern declarations must match CGEN core types.
- Feeds generated opcode/disassembler sources such as `m32c-dis.c` and likely `m32c-opc.*` via shared enum values and keyword declarations.

Integration role:
- This is effectively the ABI contract inside the generated M32C opcode subsystem. Operand indices used in switch statements, field names stored in `CGEN_FIELDS`, and keyword-table externs all depend on this header staying exactly aligned with the rest of the generated set.

Risks:
- Because it is generated, manual edits are both discouraged and fragile; any local change would be overwritten and could desynchronize enum numbering from companion generated sources.
- The huge operand enum is index-sensitive. Any generation mismatch across files would cause incorrect operand decoding/printing rather than obvious compile failures.
- Consumers rely on attribute bit positions and non-boolean table layout conventions; subtle CGEN generator changes could break older helper code.

Study notes:
- Read this as a schema, not logic. The most useful anchors are `MACH_ATTR`, `ISA_ATTR`, `CGEN_OPERAND_TYPE`, and the keyword-table externs.
- For behavior, pair operand IDs here with the `switch` in `m32c-dis.c`; pair field IDs here with extractor code elsewhere.
