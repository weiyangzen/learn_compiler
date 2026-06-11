# Research: sources/bpf-next/arch/mips/include/asm/elfcore-compat.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/elfcore-compat.h`
- Purpose: compat core-dump layout glue for MIPS’s dual 32-bit ABIs.
- Important symbols/config: `compat_elf_gregset_t`, `struct o32_elf_prstatus`, `PRSTATUS_SIZE`, `SET_PR_FPVALID`.
- Dependencies/integration/risk: depends on thread flag `TIF_32BIT_REGS` to choose between n32-sized compat layout and true o32 layout. Risk is that consumers must use the macros instead of assuming one fixed struct size.
