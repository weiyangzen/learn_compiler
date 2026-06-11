# Research: sources/bpf-next/arch/mips/include/asm/mips-boards/sead3-addr.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-boards/sead3-addr.h`
Purpose: SEAD3 board physical address map. It enumerates target decode regions, GIC/shared/local sections, USB, SRAM/FPGA/flash ranges, and a handful of PIC32/CPLD register bits such as `SEAD3_PI_PIC32_USB_STATUS_*`; dependencies are none beyond basic constants. Integration is board bring-up and fixed MMIO targeting; risk is that it is pure address catalog data with no type safety.
