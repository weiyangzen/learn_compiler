# Research: sources/bpf-next/arch/mips/include/asm/kgdb.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/kgdb.h`
Architecture contract for MIPS KGDB. It computes GDB register width from `_MIPS_ISA`/`CONFIG_32BIT`, defines packet/register constants (`BUFMAX`, `DBG_MAX_REG_NUM`, `BREAK_INSTR_SIZE`), and declares trap/breakpoint entry points. Dependencies are kernel-only and tied to `asm/sgidefs.h`, `struct pt_regs`, and low-level exception vectors; integration role is the register-layout and trap ABI between KGDB core and MIPS exception handling. Risks/study notes: `NUMREGBYTES`/`NUMCRITREGBYTES` use `sizeof(GDB_SIZEOF_REG)` even though `GDB_SIZEOF_REG` is already a `sizeof(...)` macro, which is worth validating because it can silently skew layout assumptions.
