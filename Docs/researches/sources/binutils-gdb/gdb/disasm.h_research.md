# Research: sources/binutils-gdb/gdb/disasm.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/disasm.h`
Purpose: public interface and class structure for GDB disassembly helpers. Important symbols: `gdb_disassemble_info`, `gdb_printing_disassembler`, `gdb_non_printing_disassembler`, `gdb_disassembler`, `disasm_insn`, `gdb_pretty_print_disassembler`, and exported helpers like `gdb_disassembly`, `gdb_print_insn`, `gdb_insn_length`, `gdb_buffered_insn_length`. Dependencies: libopcodes callback types from `dis-asm.h`, `ui_file`, `ui_out`, and `gdbarch`. Integration role: encapsulates `disassemble_info` lifecycle and callback wiring so higher-level code can print, probe, or size instructions without duplicating libopcodes setup. Risks/study notes: styling behavior is partly encoded in constructor-time stream capabilities and static flags; `gdb_disassembler` owns the buffering/error propagation semantics, while non-printing variants are used for capability probing and buffered-length queries.
