# Research: sources/binutils-gdb/gdb/disasm-selftests.c

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/disasm-selftests.c`
Purpose: self-tests for disassembler behavior across architectures. Key routines are `get_test_insn` (arch-specific or breakpoint-based instruction selection), `print_one_insn_test`, `buffered_insn_length_test`, `memory_error_test`, and exported helper `disassemble_insn`; multiple local `gdb_disassembler_test` subclasses inject synthetic memory readers. Dependencies include disassembler APIs, selftest registration, architecture enumeration, breakpoint-kind hooks, and verbose debug output. Integration role: regression coverage for instruction printing, buffered length computation, and memory-error propagation across many `gdbarch` instances. Risks/study notes: several architectures are explicitly skipped or special-cased because opcode backends or breakpoint-kind logic are incomplete; tests rely on architecture handlers being registered and may expose backend-specific assumptions about instruction bundle size.
