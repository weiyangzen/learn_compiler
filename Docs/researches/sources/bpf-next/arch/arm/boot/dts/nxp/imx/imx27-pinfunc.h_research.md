# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx27-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx27-pinfunc.h`
- Purpose: i.MX27 pinmux binding header using the older two-cell `<pin mux_id>` representation.
- Important symbols: the header comment explains the mux ID bit layout, including function select, direction, GPIO output config, and GPIO input config A/B. Macros cover ports 1-6.
- Dependencies: DTS consumers plus the i.MX27 pinctrl binding semantics described in the comments.
- Integration role: maps pads to LCD, USB host/OTG, CSI, SD/MMC, SSI, UART, CSPI, FEC, ATA/PCMCIA, I2C, keypad, NAND, and ETM trace functions.
- Risks: as with i.MX1, the mux IDs carry more than alternate-function choice. Misreading a macro as “just mux select” can create wrong drive direction or GPIO interrupt setup. The table is large and mixes debug/trace and functional muxes heavily, so accidental collisions are easy.
- Study notes: the visible pattern is that alternate modes are often named by subsystem-specific reuse of the same pins, especially USB/FEC/ATA trace overlaps. For board study, the comments describing the mux-ID bitfields are the first thing to internalize.
