# Research: sources/binutils-gdb/opcodes/avr-dis.c

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/avr-dis.c`
- Purpose: AVR target disassembler entry point for libopcodes; decodes a 16-bit base word plus optional second word into mnemonic, operands, comments, and branch/call metadata for `disassemble_info`.
- Important symbols: `struct avr_opcodes_s` describes table entries loaded from `opcode/avr.h`; `avr_operand` decodes constraint letters into textual operands and side effects like `info->insn_type`; `avrdis_opcode` reads one 16-bit little-endian word; `print_insn_avr` does table matching, operand formatting, and styled output.
- Configuration/encoding model: decoding is table-driven via `avr_opcodes[]`, with masks lazily derived once from textual bit patterns in `opcode->opcode`; special handling exists for tiny ISA filtering (`AVR_ISA_TINY` vs `bfd_mach_avrtiny`) and for `AVR_DISP0_P` aliasing `ldd/std` forms to `ld/st`.
- Dependencies: relies on `disassemble.h` styles/callbacks, `bfd_getl16`, `xmalloc`, localization via `_()`, and AVR-specific macros from `opcode/avr.h`.
- Integration role: fills `disassemble_info` branch metadata (`dis_jsr`, `dis_branch`, `dis_condbranch`, targets) and optionally prints symbolic addresses via `print_address_func`, so objdump/GDB can annotate control flow.
- Risks/study notes: static globals (`comment_start`, `avr_bin_masks`, `initialized`) make initialization process non-reentrant; operand decoding mixes formatting with semantic side effects; several operand cases depend on external macros like `AVR_UNDEF_P` and `REGISTER_P`, so correctness is split across this file and generated opcode metadata.
