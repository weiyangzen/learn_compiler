# Research: sources/bpf-next/arch/mips/include/asm/dec/ioasic_addrs.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/ioasic_addrs.h`
- Purpose: address map and register/bit definitions for the DEC “JUNKIO” / I/O ASIC block and onboard device slots.
- Important symbols/config: slot offsets (`IOASIC_*`), register offsets (`IO_REG_*`), DMA/System Support Register bits (`IO_SSR_*`), and common low 16-bit SSR machine-control bits (`KN0X_IO_SSR_*`).
- Dependencies/integration/risk: pure constant header used by DEC drivers and interrupt code. Risk is model variance: several fields are “all systems”, “except Maxine”, or “Maxine”, so consumers must pair it with the correct machine header.
