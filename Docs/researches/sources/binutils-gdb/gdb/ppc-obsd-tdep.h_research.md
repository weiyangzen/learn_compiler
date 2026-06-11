# Research: sources/binutils-gdb/gdb/ppc-obsd-tdep.h

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-obsd-tdep.h`
- Purpose: declaration header for OpenBSD/PowerPC offset tables, regsets, and combined gregset helpers.
- Important symbols/config:
  - Exposes `ppcobsd_reg_offsets` and `ppcobsd_fpreg_offsets`.
  - Exposes `ppcobsd_gregset` and `ppcobsd_fpregset`.
  - Declares `ppcobsd_supply_gregset` / `ppcobsd_collect_gregset`, which are special because OpenBSD’s general note may also carry FP state.
- Dependencies: `struct regset`, `struct regcache`, and generic PPC offset types.
- Integration role: shared surface between native code and OSABI/core-note code.
- Risks/study notes: consumers need to know that “gregset” here may include floating-point payload too; it is not a pure GPR-only layout.
