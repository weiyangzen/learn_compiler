# Research: sources/binutils-gdb/include/opcode/mmix.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/mmix.h`
- Defines the MMIX opcode-table ABI: special register aliases, instruction categories, operand-shape taxonomy, and `struct mmix_opcode`.
- Important symbols: `struct mmix_spec_reg`, `enum mmix_insn_type`, `enum mmix_operands_type`, `struct mmix_opcode`, extern tables `mmix_opcodes[]` and `mmix_spec_regs[]`.
- Operand typing is unusually semantic: enums mix normal instruction operand layouts with pseudo-directive markers like `mmix_operands_loc`, `mmix_operands_octa`, `mmix_operands_local`, etc., so the same table drives both instruction parsing and MMIXAL-like directives.
- Dependencies/integration: no direct includes; downstream assembler/disassembler code is expected to interpret `operands` and `type` together, and walk `mmix_spec_regs[]` until `name == NULL`.
- Constants like `PUSHGO_INSN_BYTE`, `SETL_INSN_BYTE`, `SWYM_INSN_BYTE`, and `MAX_GREGS` support synthetic instruction generation and register allocation logic outside this header.
- Risks: no include guard; operand enum overloads parsing semantics and pseudo-op identification into one field; correct GNU-vs-MMIXAL syntax behavior depends on comments and external parser logic, not compile-time typing.
- Study notes: focus on how `operands` encodes parser/disassembler behavior; `type` is a separate execution-class hint used mostly for disassembly/presentation.
