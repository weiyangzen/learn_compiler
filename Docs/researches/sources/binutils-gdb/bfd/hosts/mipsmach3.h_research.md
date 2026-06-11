# Research: sources/binutils-gdb/bfd/hosts/mipsmach3.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/mipsmach3.h`
- Purpose: Mach3/MIPS host constants for traditional core parsing.
- Important symbols/configuration: `HOST_PAGE_SIZE=NBPG`, `HOST_MACHINE_ARCH=bfd_arch_mips`, runtime addresses from `USRTEXT/USRDATA/USRSTACK`.
- Dependencies: `<machine/vmparam.h>`, `<machine/machparam.h>`, `<sys/param.h>`.
- Integration role: thin OS/arch mapping layer for shared core logic.
- Risks: completely dependent on legacy Mach header availability and naming.
- Study notes: unlike `i386mach3.h`, no `UPAGES` fixup is needed here.
