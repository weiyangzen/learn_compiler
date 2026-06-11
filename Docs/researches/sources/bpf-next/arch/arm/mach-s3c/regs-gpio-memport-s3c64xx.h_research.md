# Research: sources/bpf-next/arch/arm/mach-s3c/regs-gpio-memport-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-gpio-memport-s3c64xx.h`
- Purpose: defines S3C64XX memory-port GPIO sleep/drive registers such as `MEM0CONSTOP`, `MEM0CONSLP*`, and `MEM*DRVCON`.
- Dependencies/integration: PM save lists in `pm-s3c64xx.c` persist these over suspend. Risk: these are raw register macros only; meaning depends on board memory wiring.
