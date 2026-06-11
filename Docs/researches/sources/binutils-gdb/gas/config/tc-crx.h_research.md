# Research: sources/binutils-gdb/gas/config/tc-crx.h

Source group: `group-000178-9e3acfebfd79`
Grouped report: `Docs/researches/groups/group-000178-9e3acfebfd79_research.md`

## `sources/binutils-gdb/gas/config/tc-crx.h`
Purpose: CRX target header defining GAS integration macros for target identity, relaxation, relocation forcing, `.cons` relocation behavior, and instruction alignment checks.

Important symbols/configuration:
- Target identity: `TARGET_FORMAT "elf32-crx"`, `TARGET_ARCH bfd_arch_crx`, little-endian.
- Relocation policy: `TC_FORCE_RELOCATION(crx_force_relocation)`, `tc_fix_adjustable(fixP) 0`.
- Relaxation integration: `TC_GENERIC_RELAX_TABLE md_relax_table`, `TC_LINKRELAX_FIXUP(seg) (seg->flags & SEC_ALLOC)`.
- `.cons` relocation override: `TC_CONS_FIX_NEW` maps 1/2/4-byte constants to `BFD_RELOC_CRX_NUM8/16/32`.
- Code invariants: `DWARF2_LINE_MIN_INSN_LENGTH 2`, `md_frag_check` enforces 2-byte instruction alignment.
- Misc: `WORKING_DOT_WORD`, `LOCAL_LABEL_PREFIX '.'`, `md_undefined_symbol(s) 0`.

Dependencies:
- Expects `crx_force_relocation` and `md_relax_table` from `tc-crx.c`.

Integration role:
- Ensures CRX numeric data directives use CRX-specific relocation numbers rather than generic BFD relocs.
- Tells generic GAS not to adjust relocations away, preserving linker-relaxation semantics.

Risks:
- `TC_LINKRELAX_FIXUP` fixes all allocated sections, not just code, so behavior differs slightly from CR16’s narrower rule.
- Because `TC_CONS_FIX_NEW` is macro-based and ignores `RELOC`, callers must rely on CRX size-derived relocation semantics.

Study notes:
- This is the compact summary of CRX backend policy; read it before the C file to understand why fixups and alignment are treated conservatively.
