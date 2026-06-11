# Research: sources/binutils-gdb/gas/config/tc-z8k.c

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/tc-z8k.c`
This is the Z8000 assembler backend, covering segmented vs. unsegmented mode selection, pseudo-ops, operand parsing (`parse_reg`, `get_operand(s)`), opcode variant matching against `opcodes/z8k-opc.h`, nibble-level instruction construction, reloc creation, and fixup application. It depends on GAS core, the generated/static opcode table in `z8k-opc.h`, and BFD relocation codes; generic integration is through `md_begin`, `md_assemble`, `md_parse_option`, `md_apply_fix`, and `tc_gen_reloc`. Main risks are heavy global scratch state (`da_operand`, `imm_operand`, `reg[]`, condition/control/flag globals), aborting unimplemented relax hooks, and the nontrivial nibble encoding path in `build_bytes`, which is the critical study point.
