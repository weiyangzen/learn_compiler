# Research: sources/bpf-next/include/dt-bindings/pinctrl/omap.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/omap.h`
Purpose: OMAP pinctrl DT constants for mux modes, pull/input/off-mode flags, and helper macros that translate physical pad addresses into padconf offsets.

Important symbols/configuration: `MUX_MODE0..7` define mux selector values; `PULL_ENA`, `PULL_UP`, `INPUT_EN`, `OFF_*`, `WAKEUP_*` are bitmasks for pad configuration words. Convenience composites like `PIN_INPUT_PULLUP` and `PIN_OFF_OUTPUT_HIGH` encode common active/off states. `OMAP_IOPAD_OFFSET()` and family-specific helpers (`OMAP3_CORE1_IOPAD`, `AM33XX_PADCONF`, `OMAP4_IOPAD`, etc.) turn SoC-specific register addresses into DT cells.

Dependencies/integration role: standalone header used directly in OMAP/AM/DM DTS files. The odd-looking helper macros that expand to adjacent tokens are intentional DT-binding helpers for multi-cell pin entries, not normal C-callable functions.

Risks: these macros are highly binding-format-specific; using them in ordinary C would be nonsensical. Address-base constants are SoC-family sensitive, so copying the wrong helper can silently target the wrong pad offset. Active-mode and off-mode flags are bitwise-composable, making invalid but syntactically valid combinations possible.

Study notes: the main split is between mode selection, live electrical settings, off-state settings, and address-to-offset helpers. The named UART RX constants at the end are convenience offsets often used for wakeup pins.
