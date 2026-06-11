# Research: sources/binutils-gdb/gas/config/tc-epiphany.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-epiphany.h`
- Purpose: target glue for Epiphany’s CGEN backend.
- Important symbols/config: `TC_EPIPHANY`, `TARGET_FORMAT "elf32-epiphany"`, `LITERAL_PREFIXPERCENT_BIN`, `DOUBLESLASH_LINE_COMMENTS`, `TC_HANDLES_FX_DONE`, `TC_CGEN_MAX_RELAX(insn,len) 4`, `O_PIC_reloc O_md1`.
- Integration role: connects final ELF processing, section-flag hook, operand parsing, fix adjustability, relaxation table, alignment filler, and `md_apply_fix` override into generic GAS/CGEN code.
- Risks/study notes: duplicated `TARGET_FORMAT` and `MD_APPLY_SYM_VALUE` macros are harmless here but are maintenance noise; alignment policy is explicit and nontrivial (`MAX_MEM_FOR_RS_ALIGN_CODE` plus `epiphany_handle_align`).
