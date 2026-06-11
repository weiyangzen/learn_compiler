# Research: sources/binutils-gdb/opcodes/pru-opc.c

Source group: `group-000574-3ff2beeaf536`
Grouped report: `Docs/researches/groups/group-000574-3ff2beeaf536_research.md`

## `sources/binutils-gdb/opcodes/pru-opc.c`
Purpose: Static PRU register-name table and opcode-definition table shared by the assembler and disassembler. This file is declarative: it maps encodings to mnemonics, operand templates, ISA revision tags, masks/matches, and overflow policies.

Important symbols/configuration:
- `DECLARE_REG(name, index)`: expands each architectural register into 8 selectable views: `.b0-.b3`, `.w0-.w2`, and full register.
- `pru_regs[]`: register naming table; includes ABI-like aliases `sp`, `ra`, `fp` plus alternate raw names `r2/r3/r4`.
- `pru_num_regs`: exported register count used by disassembly assertions/indexing.
- `pru_opcodes[]`: master opcode table. Entries encode:
  - mnemonic string
  - revision gate like `REV_V1`..`REV_V4`
  - instruction id like `prui_add`
  - operand template string such as `"d,s,b"`
  - `match`/`mask` constants
  - flags like `PRU_INSN_MACRO`, `PRU_INSN_LDI32`
  - overflow handler symbol
- `DECLARE_FORMAT1_OPCODE`: macro to compact arithmetic/logical format-1 opcode declarations.
- `bfd_pru_num_opcodes`: exported table size.

Dependencies:
- `opcode/pru.h` defines `struct pru_reg`, `struct pru_opcode`, all `OP_MATCH_*`, `OP_MASK_*`, shift constants, revision constants, and overflow handler identifiers.
- The disassembler in `pru-dis.c` consumes `pru_regs`, `pru_num_regs`, and `pru_opcodes`.

Integration role:
- Central source of truth for PRU instruction syntax and matching.
- Macro entries like `nop`, `mov`, `ret`, `call`, `fill`, `zero` are deliberately exposed to the disassembler because `pru_find_opcode` prefers `PRU_INSN_MACRO`.
- The special `ldi32` entry is flagged `PRU_INSN_LDI32`; visible disassembly code explicitly skips it during normal opcode matching, implying it is assembler-oriented or requires multi-insn treatment elsewhere.

Risks:
- Table correctness is critical; mask/match overlap or arg-string mistakes directly affect both assembly and disassembly.
- Alias-heavy register table means multiple textual names map to the same encoded register, so printed output depends on table order and selector indexing assumptions.
- The revision tags are stored but not enforced in the visible PRU disassembler code; version filtering may happen elsewhere, but it is not visible here.
- Macro encodings hardcode default operand bits; changes to instruction field layout must update these literals carefully.

Study notes:
- Operand template letters here correspond directly to switch cases in `pru_print_insn_arg`.
- `nop` is encoded as a fully specified `or` of zero registers; `mov` is an `or` with zero immediate and `IO` set.
- Load/store and transfer instructions (`lbbo/sbbo/lbco/sbco/xin/xout/...`) demonstrate how non-arithmetic formats are still normalized into the same table schema.
