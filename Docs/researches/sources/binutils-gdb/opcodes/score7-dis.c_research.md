# Research: sources/binutils-gdb/opcodes/score7-dis.c

Source group: `group-000577-7802139c5957`
Grouped report: `Docs/researches/groups/group-000577-7802139c5957_research.md`

## `sources/binutils-gdb/opcodes/score7-dis.c`
Purpose: SCORE7 disassembler backend for GNU opcodes. It decodes 16-bit, 32-bit, and SCORE parallel-composed (“pce”) instructions and prints operands through `disassemble_info`.

Important symbols/configuration:
- `struct score_opcode` and `score_opcodes[]`: ordered decode table; comments explicitly require top-down search because overlapping masks exist.
- `print_insn_score32` / `print_insn_score16`: interpret the table’s `%...` operand mini-language (`%b`, `%j`, bit ranges with `r/d/i/x`, conditional chars with `` ` `` / `'`).
- `s7_print_insn`: entry point; reads memory, chooses endian, detects 16-bit vs pce vs 32-bit, strips 32-bit parity bits before decode.
- `regnames[]`, `regname_selected`, `score_regnames`: register naming policy, currently only GCC-style names.
- `print_insn_parallel_sym`: formatting for dual 16-bit parallel output.

Dependencies/integration role:
- Uses `dis-asm.h`/`disassemble_info` callbacks for memory reads, formatted output, address printing, and memory errors.
- Pulls in BFD/ELF SCORE headers; the in-file FIXME says some ELF includes do not belong here.
- Acts as the SCORE-specific printer that objdump/gdb-style consumers call through `s7_print_insn`.

Risks:
- Unknown or malformed encodings hit `abort()` unless `SCORE_SIMULATOR_ACTIVE` is enabled; this is harsh for library code.
- Table maintenance is fragile: ordering changes can silently misdecode instructions.
- Several mnemonics share identical masks/values (`mul`/`maz`, `mul.f`/`maz.f`, `mulu`/`mazu`); only first-match behavior decides output spelling.
- Immediate/sign-extension logic is handwritten in multiple places and easy to get wrong for new formats.

Study notes:
- Start with `s7_print_insn`; it explains instruction-width detection and parity stripping.
- Then read the `%` formatter in `print_insn_score32`, because the opcode table is data-driven and most semantics live there.
- Watch the special-case scaling for `ldc*`/`stc*` immediates and the branch/jump target reconstruction.
