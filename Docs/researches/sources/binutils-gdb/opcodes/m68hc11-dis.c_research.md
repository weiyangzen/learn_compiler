# Research: sources/binutils-gdb/opcodes/m68hc11-dis.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m68hc11-dis.c`
Purpose: hand-written disassembler for Motorola 68HC11, 68HC12, S12X, and XGATE. Unlike the M32R files, this is not CGEN-generated.

Important symbols/configuration: `read_memory`, `print_indexed_operand`, `print_insn`, and the four public wrappers (`print_insn_m68hc11`, `print_insn_m68hc12`, `print_insn_m9s12x`, `print_insn_m9s12xg`). Register name tables and page-mask macros drive architecture-specific decode rules.

Dependencies: opcode metadata from `opcode/m68hc11.h` and the standard `disassemble_info` callback interface.

Integration role: target-specific decoder that manually walks opcode tables, page prefixes, aliases, indexed-addressing bytes, relative branches, banked HC12 addresses, and XGATE-specific encodings.

Risks: decode flow is heavily stateful (`pos`, `offset`, `format`, page flags) and full of architecture/version special cases. `print_indexed_operand` encodes a large amount of mode grammar directly. MOV and banked-address handling have bespoke offset adjustments that are easy to regress.

Study notes: this file is the opposite of the CGEN M32R stack: policy and syntax live in hand-written control flow, not generated tables. If modifying it, study the HC12 indexed-byte decoder and the MOV source/destination offset comments first; those are the densest correctness hotspots.
