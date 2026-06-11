# Research: sources/binutils-gdb/opcodes/lm32-desc.h

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-desc.h`
- Purpose: generated public description header for LM32. It defines architecture constants, enums, attribute indices/accessors, operand/field/hardware/instruction type identifiers, and core `cgen_fields`-adjacent declarations used across opcodes code.
- Important symbols/config: `CGEN_ARCH lm32`, `CGEN_MIN_INSN_SIZE`/`CGEN_MAX_INSN_SIZE` both 4, `CGEN_INT_INSN_P 1`, `CGEN_MNEMONIC_OPERANDS`, opcode enum `OPCODES`, operand enum `CGEN_OPERAND_TYPE`, field enum `IFIELD_TYPE`, and attribute accessor macros like `CGEN_ATTR_CGEN_OPERAND_SIGNED_VALUE`.
- Dependencies: pulls in `opcode/cgen.h` after defining LM32-specific enums/macros so generic CGEN code can specialize correctly. Declares extern tables produced in `lm32-desc.c`.
- Integration role: shared ABI contract across `lm32-asm.c`, `lm32-dis.c`, `lm32-ibld.c`, `lm32-opc.c`, and semantic consumers. Most switch statements in this subset key off the enums defined here.
- Risks/study notes: `CGEN_MNEMONIC_OPERANDS` affects hashing/parsing assumptions even though LM32 syntax is mostly conventional; worth keeping in mind when tracing mnemonic matching. Any enum reorder would ripple through generated tables and switch dispatchers.
