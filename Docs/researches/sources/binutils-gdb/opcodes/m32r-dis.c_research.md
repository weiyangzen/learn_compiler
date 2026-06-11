# Research: sources/binutils-gdb/opcodes/m32r-dis.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-dis.c`
Purpose: generated M32R disassembler front-end and printer. It decodes bytes into `CGEN_FIELDS` and prints syntax according to the opcode tables.

Important symbols/configuration: `my_print_insn` handles M32R’s mixed 16/32-bit and parallel-instruction layout. `m32r_cgen_print_operand` is the central operand printer switch. `print_normal`, `print_address`, and `print_keyword` implement default rendering. `print_insn` performs lookup, extract, and print. `print_insn_m32r` manages cached CPU descriptors.

Dependencies: `disassemble_info` callbacks, CGEN lookup/extract/print functions, BFD bit extraction, keyword tables from `m32r-desc.c`, and opcode/field metadata from `m32r-opc.c` and `m32r-ibld.c`.

Integration role: this is the public disassembly entry point. It opens or reuses a `CGEN_CPU_DESC`, initializes opcode/build tables, reads memory, compensates for M32R alignment/parallel encoding, extracts fields, and prints the matched syntax.

Risks: CPU descriptor caching uses static mutable state and a linked list, so it is not thread-safe and grows with new config combinations. `my_print_insn` has target-specific address/alignment rules, especially around the parallel separator and the top-bit stripping. Unknown-insn fallbacks can hide which stage failed.

Study notes: immediate formatting differs by operand kind. For example, signed immediates print with `#`, raw `hash` prints a literal `#`, and reloc/address-like operands go through `print_address_func`.
