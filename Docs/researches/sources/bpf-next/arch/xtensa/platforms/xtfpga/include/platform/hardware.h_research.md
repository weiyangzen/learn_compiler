# Research: sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/hardware.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/hardware.h`
- Purpose: hardware map for XTAVNET/XTFPGA-family boards.
- Important symbols/config: IRQ assignment switches on `CONFIG_XTENSA_MX`; physical addresses for UART, FPGA registers, clock frequency register, DIP switches, software reset, OpenCores Ethernet region/buffer SRAM, and Cypress USB controller.
- Dependencies: Xtensa address constants like `XCHAL_KIO_PADDR` and `IOADDR()`.
- Integration role: central source for platform device resource tables and low-level MMIO accesses in `setup.c` and `lcd.c`.
- Risks/study notes: comments still refer to “XTAVNET”; consumers must distinguish physical vs virtual address macros carefully.
