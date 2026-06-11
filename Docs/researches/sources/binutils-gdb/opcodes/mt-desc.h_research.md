# Research: sources/binutils-gdb/opcodes/mt-desc.h

Source group: `group-000569-9c68bb00af3b`
Grouped report: `Docs/researches/groups/group-000569-9c68bb00af3b_research.md`

## `sources/binutils-gdb/opcodes/mt-desc.h`
- Purpose: public generated descriptor header for the MT CGEN target. It defines architecture-wide constants, enums, attribute indices/accessors, operand/ifield/hardware type IDs, and external declarations shared across opcode, build/extract, and disassembly code.
- Important configuration: fixed-width ISA properties are encoded here: `CGEN_INSN_LSB0_P 1`, `CGEN_MIN_INSN_SIZE 4`, `CGEN_MAX_INSN_SIZE 4`, `CGEN_INT_INSN_P 1`, `CGEN_MNEMONIC_OPERANDS`, and maxima like `CGEN_ACTUAL_MAX_SYNTAX_ELEMENTS 40`.
- Key enums: machine families `MACH_BASE`, `MACH_MS1`, `MACH_MS1_003`, `MACH_MS2`; single ISA `ISA_MT`; opcode enums `INSN_OPC`, multistage opcode enums `INSN_MSOPC`; ifield/operand/hardware enums provide the stable numeric IDs used as array indexes throughout generated code.
- Attribute model: macros such as `CGEN_ATTR_CGEN_IFLD_*`, `..._OPERAND_*`, and `..._INSN_*` decode packed boolean/non-boolean attribute storage from CGEN tables. These attributes drive support filtering, sign extension, PC-relative formatting, hazard tags, etc.
- Dependencies/integration role: includes `opcode/cgen.h` after defining target-specific enums/macros so generic CGEN infrastructure can instantiate correctly for MT. Other MT source files depend on this header for IDs and layout compatibility.
- Risks/study notes: many invariants are compile-time contract points. Changing enum order or counts would break table indexing across all generated `.c` files. `MAX_OPERANDS 55` is not the last enum value plus one by accident; it must stay synchronized with the generated operand tables.
