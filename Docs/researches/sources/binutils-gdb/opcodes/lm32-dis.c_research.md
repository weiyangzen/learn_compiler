# Research: sources/binutils-gdb/opcodes/lm32-dis.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-dis.c`
- Purpose: CGEN-generated LM32 disassembler front end. It reads instruction bytes, finds a matching `CGEN_INSN`, extracts operands, and prints assembly syntax.
- Important symbols/config: `lm32_cgen_print_operand` dispatches per-operand rendering; `print_normal`, `print_address`, `print_keyword` handle scalar/address/keyword formatting; `print_insn_normal` walks syntax templates; `print_insn_lm32` is the external entry point with CPU-descriptor caching.
- Dependencies: uses `disassemble_info` callbacks for memory reads, printing, and address formatting; depends on opcode tables from `lm32_cgen_init_opcode_table` and extraction handlers from `lm32_cgen_init_ibld_table`; BFD arch/mach lookup seeds the descriptor.
- Integration role: mirror image of `lm32-asm.c`. It decodes with `lm32-ibld.c`, renders with syntax from `lm32-opc.c`, and caches `CGEN_CPU_DESC` instances by ISA/mach/endian to avoid rebuilding tables every instruction.
- Risks/study notes: unknown instructions print `*unknown*` and fall back to default instruction width. Branch/call operands are printed through `print_address` with `PCREL_ADDR`, so target computation correctness depends on extraction logic in `lm32-ibld.c`. Descriptor cache keys compare ISA/mach/endian, but `prev_insn_endian` is tracked separately only during creation.
