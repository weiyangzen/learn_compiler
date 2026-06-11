# Research: sources/binutils-gdb/gdb/ppc-linux-tdep.h

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-linux-tdep.h`
- Purpose: public Linux/PPC interface for regsets and Linux-only extra register numbers.
- Important symbols/config:
  - Regset accessors: `ppc_linux_gregset`, `ppc_linux_fpregset`, `ppc_linux_vrregset`, `ppc_linux_vsxregset`, `ppc_linux_cgprregset`, `ppc_linux_cvmxregset`.
  - Extra register numbers `PPC_ORIG_R3_REGNUM` and `PPC_TRAP_REGNUM` extend the base PPC register file for syscall restart handling.
  - `ppc_linux_trap_reg_p` gates whether those Linux-only registers are actually present/usable.
  - Extern `regset` objects expose optional Linux note sections for PPR/DSCR/TAR/EBB/PMU/HTM.
- Dependencies: depends on base numbering and `PPC_NUM_REGS` from `ppc-tdep.h`.
- Integration role: lets other GDB PPC/Linux code consume Linux-specific regset descriptors without duplicating layout logic.
- Risks/study notes: the header encodes the convention that Linux-specific pseudo/extra registers live above the generic PPC register block; callers must still check presence via `ppc_linux_trap_reg_p`.
