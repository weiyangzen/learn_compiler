# Research: sources/binutils-gdb/gas/config/tc-loongarch.h

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-loongarch.h`
- Purpose: target hook header for LoongArch, configuring GAS for relaxation-heavy ELF assembly.
- Important configuration: little-endian, target arch `bfd_arch_loongarch`, target mach from `loongarch_mach()`, dynamic target format, `REPEAT_CONS_EXPRESSIONS`, `WORKING_DOT_WORD`, object attributes v1 support.
- Important hooks:
  - lifecycle: `md_after_parse_args`, `md_begin`-adjacent pseudo insertion, `md_end`, `md_finish`, `md_pre_output_hook`, ELF final processing.
  - relaxation/alignment: `md_relax_frag`, custom `md_do_align`, `HANDLE_ALIGN`, `TC_LINKRELAX_FIXUP`, `MAX_MEM_FOR_RS_ALIGN_CODE`.
  - relocation policy: `tc_fix_adjustable(fixp) 0`, `md_allow_local_subtract 0`, `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_LOCAL`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_FORCE_RELOCATION_LOCAL 1`, `TC_VALIDATE_FIX_SUB 1`.
  - DWARF/CFI: fixed-advance-pc use, target CFI init, custom DWARF register parsing.
- Important types: `reloc_info` carries reloc code plus `expressionS`; `MAX_RELOC_NUMBER_A_INSN` is 20.
- Dependencies: tightly coupled to the substantial logic in `tc-loongarch.c`, especially relaxation and relocation rewriting.
- Integration role: encodes the target’s fundamental design choice: do not let GAS resolve much locally when linker relaxation may change layout.
- Risks: many defaults are intentionally conservative, pushing work to the linker; mixing relax/norelax objects is explicitly called out as problematic for some debug/eh cases.
- Study notes: this header explains the backend’s philosophy better than the C file does: preserve relocations, disable local subtraction resolution, and make alignment/CFI/linkrelax cooperation first-class.
