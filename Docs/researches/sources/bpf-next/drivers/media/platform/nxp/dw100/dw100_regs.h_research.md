# Research: sources/bpf-next/drivers/media/platform/nxp/dw100/dw100_regs.h

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/dw100/dw100_regs.h`
- **Purpose:** Register map and bitfield macros for the DW100 dewarper hardware.
- **Important symbols/config:** Defines control/status registers (`DW100_DEWARP_CTRL`, `DW100_MAP_LUT_*`, `DW100_SRC_IMG_*`, `DW100_DST_IMG_*`, `DW100_INTERRUPT_STATUS`, `DW100_BUS_CTRL`) and all field encoders/decoders needed by `dw100.c`.
- **Dependencies:** Consumed directly by the hardware-programming helpers in `dw100.c`.
- **Integration role:** Encodes the driver/hardware ABI at the register level, including address shifting by 4 bits for buffer/LUT base registers and packed width/height fields.
- **Risks:** Address and size macros truncate/shift values into hardware field widths; callers must guarantee alignment and size limits before programming. Interrupt status helpers mix raw bits, enable bits, and write-one-to-clear encoding in one register, so ordering matters.
- **Study notes:** The macros reveal important hardware assumptions: DMA addresses are 16-byte aligned, output size registers store sizes shifted right by 4, and interrupt “error status” is derived from bits 1..7.
