# Research: sources/bpf-next/arch/arm/boot/dts/microchip/sama7d65-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/microchip/sama7d65-pinfunc.h`
- Purpose: SAMA7D65 pinmux binding header for device tree users.
- Important symbols: same `PINMUX_PIN(no, func, ioset)` scheme as SAMA5D2, but with a newer peripheral mix including more `FLEXCOM`, `I2SMCC`, `PDMC`, `LCDC`, `SDMMC2`, and dual GMAC-style pin groups.
- Dependencies: consumed by DTS pinctrl definitions; no local logic beyond macro encoding.
- Integration role: maps SAMA7D65 package pins to multiplexed controller endpoints and exposes alternative iosets for the same function block.
- Risks: visible naming anomalies suggest audit value: `PIN_PA16__SDMMCo_CD` likely contains a typo, `PIN_PD20__PFLEXCOM6_IO2` has an extra `P`, `PIN_PC11__D3` is accidentally declared as `PIN_PC10__D3`, and some pins carry many overlapping audio/debug/timer roles. These are exactly the kinds of header defects that compile but misroute hardware.
- Study notes: compared with SAMA5D2, this file shows broader multiplexing depth and more ioset variants; for board work, confirm exact macro spelling rather than assuming family-to-family consistency.
