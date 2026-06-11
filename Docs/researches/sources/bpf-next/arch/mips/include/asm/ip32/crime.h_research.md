# Research: sources/bpf-next/arch/mips/include/asm/ip32/crime.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/ip32/crime.h`
- Purpose: full register/block description of SGI IP32 CRIME memory/interconnect controller.
- Important symbols/config: `struct sgi_crime` with ID/control/interrupt/watchdog/timer/CPU error/memory controller/ECC registers and bitfields; `CRIME_BASE`, `CRIME_HI_MEM_BASE`, global `crime` pointer.
- Dependencies/integration/risk: used by IP32 interrupt, timer, and memory/ECC code. Risk is that many registers are `unsigned long`, so layout depends on kernel word size assumptions matching hardware access conventions.
