# Research: sources/binutils-gdb/gdb/disasm.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/disasm.c`
Purpose: core GDB disassembly implementation for CLI/MI, including raw instruction dumping, mixed source+assembly views, styling, and command plumbing for disassembler options. Important symbols: `gdb_disassembler`, `gdb_disassemble_info`, `gdb_pretty_print_disassembler::pretty_print_insn`, `dump_insns`, `do_mixed_source_and_assembly`, `set_disassembler_options`, and the `INIT_GDB_FILE (disasm)` command registration. Dependencies include libopcodes `disassemble_info`, `gdbarch` hooks (`gdbarch_print_insn`, implicit/valid options), target memory reads, symtab/linetable lookup, extension-language colorization hooks, and `ui_out` for MI/CLI dual formatting. Integration role: this is the bridge between architecture-specific disassemblers and user-visible `disassemble` output, with fallback between libopcodes styling and extension-language styling. Risks/study notes: mixed source mode depends heavily on `find_sal_for_pc`, line tables, and instruction length correctness; styling logic has subtle state around assembler comments and a process-wide `use_ext_lang_colorization_p`; option validation is architecture-specific and permissive about retaining settings across arch switches.
