# Research: sources/bpf-next/arch/arm/boot/dts/microchip/sama5d2-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/microchip/sama5d2-pinfunc.h`
- Purpose: pin-function encoding table for SAMA5D2-family DTS pinctrl usage.
- Important symbols: `PINMUX_PIN(no, func, ioset)` packs pin number, mux function, and I/O set into one integer; `PIN_PAx/PBx/...` macros define numeric pins and `PIN_*__<FUNC>` macros define selectable roles.
- Dependencies: self-contained encoding plus DTS consumers; no external include is visible here.
- Integration role: provides board DTS files with symbolic mux choices across SDMMC, QSPI, SPI, FLEXCOM, timer I/O, NAND/EBI, LCD, GMAC, I2SC, PDMIC, ISC, CAN, UART, and JTAG-related pins.
- Risks: the file is dense and table-driven, so copy/paste mistakes are hard to detect. Multiple `ioset` values for the same peripheral mean that choosing the wrong alias can route to the wrong pin bank even when the function name looks correct.
- Study notes: the key semantic difference from older i.MX-style headers is the explicit `ioset` field; when comparing candidate muxes, inspect both function number and ioset, not just the textual function suffix.
