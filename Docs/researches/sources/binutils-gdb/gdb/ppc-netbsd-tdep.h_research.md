# Research: sources/binutils-gdb/gdb/ppc-netbsd-tdep.h

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-netbsd-tdep.h`
- Purpose: declaration header for NetBSD/PowerPC regset data shared with native code.
- Important symbols/config:
  - Exposes `ppcnbsd_reg_offsets`.
  - Exposes `ppcnbsd_gregset` and `ppcnbsd_fpregset`.
- Dependencies: relies on `struct ppc_reg_offsets` from generic PPC headers and `struct regset`.
- Integration role: allows native target code to reuse the same layout definitions as core/OSABI code.
- Risks/study notes: the header promises a globally visible `ppcnbsd_reg_offsets`, so it should be cross-checked against the definition strategy in `ppc-netbsd-tdep.c`.
