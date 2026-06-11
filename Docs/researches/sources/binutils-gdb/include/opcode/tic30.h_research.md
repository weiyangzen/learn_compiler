# Research: sources/binutils-gdb/include/opcode/tic30.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/tic30.h`
- Purpose: complete TMS320C30 assembler/disassembler opcode metadata lives directly in this header, as the `FIXME` comment notes. It includes register tables, indirect addressing forms, base instruction templates, and parallel-instruction templates.
- Important symbols: `tic30_regtab`, `tic30_indaddr_tab`, operand-type bitmasks (`Rn`, `Direct`, `Imm24`, etc.), `insn_template` with `operand_types` and `imm_arg_type`, the very large `tic30_optab`, and `partemplate`/`tic30_paroptab` for parallel forms.
- Dependencies/integration/risks: this is a header-defined data blob rather than a normal extern declaration, so every includer sees static copies; that reduces linkage friction but increases maintenance weight and compile cost. Study the alias-heavy branch/call families and the operand-type bitmasks carefully, because correctness depends on combining flags rather than on strong typing.
