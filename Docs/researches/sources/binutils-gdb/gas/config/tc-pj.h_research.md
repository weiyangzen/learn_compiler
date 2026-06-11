# Research: sources/binutils-gdb/gas/config/tc-pj.h

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-pj.h`
Purpose: target header for PicoJava, defining target format selection, relocation/fixup hooks, pcrel origin, and explicitly disabling relax support.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_pj`, `TARGET_FORMAT (target_big_endian ? "elf32-pj" : "elf32-pjl")`.
- `LISTING_HEADER` also depends on `target_big_endian`.
- `TC_CONS_FIX_NEW` routes data-expression fixups to `pj_cons_fix_new_pj`.
- `md_pcrel_from(FIX)` computes pcrel relative to opcode start, one byte before operand field.
- `md_convert_frag` and `md_estimate_size_before_relax` are hard-fatal macros.
- `MD_APPLY_SYM_VALUE(FIX) 0`, `EXTERN_FORCE_RELOC 0`, and `tc_fix_adjustable` rejects vtable reloc adjustments.

Dependencies:
- Depends on global `target_big_endian` state managed in `tc-pj.c`.
- Declared hooks are implemented in `tc-pj.c`.

Integration role:
- Encodes the backend’s ABI-level decisions: ELF format split by endianness, no relaxation, operand-relative pcrel semantics, and custom data-fix creation.

Risks:
- Because relax hooks fatal, any accidental use of machine-dependent relaxation infrastructure would abort assembly.
- Target format and listing header vary dynamically with mutable endian mode; late switches could affect mixed-source expectations.

Study notes:
- This header is notable for enforcing “no relax” and for the unusual pcrel base of opcode start minus one-byte operand offset.
