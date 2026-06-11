# Research: sources/bpf-next/arch/arm64/boot/dts/ti/k3-pinctrl.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/ti/k3-pinctrl.h`
Purpose: TI K3 DT binding helper header for pad configuration words. It provides bit positions, canonical pin state macros, wakeup/debounce settings, and SoC-specific `*_IOPAD()` encoding helpers.

Important symbols/configuration: low-level shifts such as `PULLUDEN_SHIFT`, `RXACTIVE_SHIFT`, `WKUP_EN_SHIFT`, then composed macros like `PIN_INPUT`, `PIN_OUTPUT_PULLUP`, `PIN_WKUP_EN_LEVEL_HIGH`, `PIN_GPIO_RANGE_IOPAD`. The `AM62*`, `AM64X`, `AM65X`, `J721E`, `J721S2`, `J722S`, `J784S4` `*_IOPAD(pa, val, muxmode)` macros pass masked pad offsets alongside the ORed configuration value/muxmode pair into DTS pinctrl cells.

Integration role: central abstraction layer for K3 pinctrl nodes, making DT source expressive and portable across K3 variants. Risks/study notes: this file is easy to misuse because many macros are partial bitfields intended to be ORed, not standalone values. Also, the `*_IOPAD()` macros are syntax helpers for multi-cell DT entries, so they only make sense in the binding context expected by the K3 pinctrl driver.
