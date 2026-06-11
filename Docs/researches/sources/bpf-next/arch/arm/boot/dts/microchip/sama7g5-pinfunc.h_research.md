# Research: sources/bpf-next/arch/arm/boot/dts/microchip/sama7g5-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/microchip/sama7g5-pinfunc.h`
- Purpose: SAMA7G5 pinmux macro catalog for DTS users.
- Important symbols: `PINMUX_PIN` plus a very large set of `PIN_*__FUNC` macros; visible peripherals include `SDMMC0/1/2`, `FLEXCOM0-11`, `G0/G1` Ethernet groups, `I2SMCC`, `PDMC`, `ISC`, `QSPI0/1`, CAN, PWM, and timer channels.
- Dependencies: device tree pinctrl consumers; no other visible include dependencies.
- Integration role: this is the authoritative symbolic mux namespace for SAMA7G5 board DTS files and build-time pinctrl descriptions.
- Risks: high macro volume and many cross-family aliases increase maintenance risk. Visible oddities include likely spelling inconsistencies such as `PWMIF1` vs `PWMFI1`, `PWM_EXTRG1`, and repeated reuse of high ioset numbers (`6`, `7`) for alternate routing. Such issues can survive preprocessing and only fail as wrong hardware behavior.
- Study notes: the file encodes a richer mux topology than SAMA5D2/SAMA7D65. When studying it, track pins by subsystem and ioset lane; the same peripheral often appears in several nonadjacent banks.
