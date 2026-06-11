# Research: sources/bpf-next/arch/mips/include/asm/sgi/wd.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/wd.h`
- Purpose: platform-data definition for SGI WD93 SCSI support.
- Key symbols: `struct sgiwd93_platform_data` with unit number, IRQ, HPC SCSI regs pointer, and WD chip register pointer.
- Dependencies/integration/risk: binds SGI platform code to the WD93 driver; depends on `hpc3.h`. No local logic beyond ABI shape.
