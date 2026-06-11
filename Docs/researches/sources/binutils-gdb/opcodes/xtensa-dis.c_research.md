# Research: sources/binutils-gdb/opcodes/xtensa-dis.c

Source group: `group-000583-df54940b0232`
Grouped report: `Docs/researches/groups/group-000583-df54940b0232_research.md`

## `sources/binutils-gdb/opcodes/xtensa-dis.c`
- Purpose: Xtensa disassembler implementation. It reads instruction bytes, consults Xtensa property tables, decodes variable-length/multi-slot instructions through the Xtensa ISA library, and prints styled operands/mnemonics.
- Important symbols/configuration: `struct dis_private` caches instruction-property table state per section plus a reusable byte buffer and `setjmp` bailout; `xtensa_coalesce_insn_tables` merges adjacent property entries when only data/no-transform flags differ; `xtensa_find_table_entry` and `xtensa_instruction_fits` enforce instruction-block boundaries; `fetch_data` reads up to max instruction size with zero padding; `print_xtensa_operand` handles register, immediate, PC-relative, and `l32r` literal display; `print_insn_xtensa` is the main decode/print routine.
- Dependencies: tightly coupled to the Xtensa ISA API (`xtensa_isa_*`, `xtensa_format_*`, `xtensa_opcode_*`, operand helpers) and ELF/property-table support from `elf/xtensa.h`. Uses `disassemble_info` callbacks for memory reads and output.
- Integration role: sits between objdump/libopcodes and the Xtensa ISA description library. It adds section-aware property-table semantics that raw opcode decoding alone would miss, including literal-pool treatment and transform/data region handling.
- Risks: substantial state is stored in function-static objects (`priv`, buffers, decode buffers), so the implementation is not reentrant/thread-safe. Section switching frees and reloads cached property entries, so lifetime assumptions matter. Error handling uses `longjmp`, which is effective but makes control flow non-local.
- Study notes: the key distinction is between “byte stream looks decodable” and “instruction is allowed here by property tables.” Follow `print_insn_xtensa` in that order: fetch, property lookup, format decode, slot decode, operand printing.
