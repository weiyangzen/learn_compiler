# Research: sources/binutils-gdb/opcodes/lm32-opc.h

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-opc.h`
- Purpose: generated LM32 opcode header exposing instruction enum values, `MAX_INSNS`, disassembler hash tuning, and the `struct cgen_fields` layout shared by parser/extractor/printer code.
- Important symbols/config: `CGEN_VERBOSE_ASSEMBLER_ERRORS` enables richer assembler diagnostics; `CGEN_DIS_HASH_SIZE 64` and `CGEN_DIS_HASH(buf,value) ((value >> 26) & 0x3f)` key disassembly lookup on the top 6 opcode bits; `enum cgen_insn_type` enumerates real and alias entries; `struct cgen_fields` stores parsed/extracted operands.
- Dependencies: included by all LM32 implementation files. The field layout must stay aligned with switch statements in `lm32-asm.c`/`lm32-ibld.c` and operand definitions in `lm32-desc.c`.
- Integration role: low-level ABI for the generated LM32 opcode subsystem. Hash macros directly affect `lm32-opc.c`’s initialization and `lm32-dis.c`’s candidate lookup performance.
- Risks/study notes: because aliases are in the same enum/table space as real instructions, code that assumes contiguous “real instruction only” numbering would be fragile. The empty `CGEN_INIT_*` macros confirm there is no LM32-specific per-stage setup in this generated layer.
