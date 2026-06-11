# Research: sources/binutils-gdb/gas/config/tc-dlx.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-dlx.c`
- Purpose: non-CGEN GAS backend for DLX with MIPS-like register aliases, operand-template parsing, and reloc/fixup emission.
- Important symbols/config: opcode hash `op_hash`, global instruction state `the_insn`, HI/LO relocation aliases (`RELOC_DLX_HI16`, `RELOC_DLX_LO16`), special-register definitions via `define_some_regs`, and `.proc`/`.endproc` state in `s_proc`.
- Dependencies/integration: uses `opcode/dlx.h`, ELF DLX headers, `bit_fix.h` support from the header, standard GAS expression/fixup APIs, and custom pseudo-ops inserted via `dlx_pop_insert`.
- Core behavior: `fix_ld_st_operand` rewrites load/store syntax into canonical `rd,rs1,imm`. `parse_operand` handles `%hi/%lo`, numeric registers (`%/$/r/R`), and symbolic expressions. `machine_ip` matches opcode argument templates and populates opcode bits or relocation metadata. `md_assemble` emits the 4-byte instruction and attaches `bit_fixS` metadata for HI/LO/REL field patching.
- Risks/study notes: parser is hand-rolled and string-based; temp buffers are fixed size; semantics borrow MIPS conventions (register names, `.proc`, HI/LO pairing); range checking is limited and often deferred to relocation handling; `the_insn` is reused global state.
