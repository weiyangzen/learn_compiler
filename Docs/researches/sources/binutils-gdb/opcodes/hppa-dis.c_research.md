# Research: sources/binutils-gdb/opcodes/hppa-dis.c

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/hppa-dis.c`
- Purpose: PA-RISC disassembler entrypoint for GNU opcodes. `print_insn_hppa` reads one 32-bit big-endian instruction, linearly matches it against `pa_opcodes`, and prints operands/completers/conditions via a compact argument mini-language in `opcode->args`.
- Important symbols: `reg_names`, `fp_reg_names`, `control_reg`; bitfield helpers `GET_FIELD`, `GET_BIT`, `GET_COMPL`, `GET_COND`; immediate extractors `extract_3/5/10/11/12/14/16/17/21/22`; printers `fput_reg`, `fput_fp_reg`, `fput_fp_reg_r`, `fput_creg`, `fput_const`.
- Dependencies: `disassemble_info` callback API (`read_memory_func`, `fprintf_func`, `print_address_func`, `memory_error_func`), `bfd_getb32`, `pa_opcodes`/`NUMOPCODES` from `opcode/hppa.h`, and HPPA sign-extension helpers from `libhppa.h`.
- Integration role: this is the formatting layer that turns the opcode table’s abstract operand specifiers into textual assembly. It also enforces a build-time architecture gate: `pa20w` opcodes are skipped when `BFD64` is unavailable.
- Risks: the `switch` over `opcode->args` is dense and fragile; correctness depends on exact synchronization with the argument grammar used in `pa_opcodes`. Several completer arrays contain `0` entries, so a bad index from table data would become a null string dereference. Opcode lookup is `O(NUMOPCODES)` per instruction.
- Study notes: the most useful reading path is `print_insn_hppa` first, then the `extract_*` helpers, then the string tables. Many odd cases are not opcode-specific here; they are driven by single-character directives like `?`, `c`, `f`, `N`, `{`.
