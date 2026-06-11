# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6797.h

Source group: `group-003007-862eb58f0b76`
Grouped report: `Docs/researches/groups/group-003007-862eb58f0b76_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6797.h`
- Purpose: very large Paris-style pin map for MT6797, covering pins `0..261`. It spans camera CSI/MIPI pads, display, modem, connectivity, audio, storage, keypad, RF/BPI, JTAG, and many debug/auxiliary routes.
- Important symbols/configuration: `static const struct mtk_pin_desc mtk_pins_mt6797[]`; nearly every pin uses `DRV_GRP3`. Early pins `0..27` are dedicated CSI lanes with no EINT support. Later regions add SPI/I2C/UART/audio/display/modem functions, then storage, SIM, BPI, MIPI, and multiple JTAG domains (`UDI`, `SCP`, `CONN_MCU`, `LTE`, `C2K`, `ANC`). Many entries expose `DBG_MON_*`, `DROP_ZONE`, or trap/test-related alternates.
- Dependencies: `"pinctrl-paris.h"`.
- Integration role: this header is the central per-pin capability database for the MT6797 pinctrl driver. The breadth of mux options indicates it is critical for board DTS correctness across almost every subsystem.
- Risks: this table is especially prone to maintenance mistakes because of scale and repetition. Almost all pins declare `NO_EINT_SUPPORT`, so any consumer assuming normal GPIO interrupt behavior would be wrong. There is a visible formatting anomaly around pin `241` (indentation before `MTK_FUNCTION(0, "GPIO241")`), which is syntactically harmless but suggests generated/manual edits mixed together. Many pins carry multiple UART/JTAG/debug aliases, so regression risk from namespace confusion is high.
- Study notes: MT6797 is the clearest example here of pinctrl tables doubling as SoC integration maps: the pin names reveal subsystem topology directly. The CSI/MIPI-only front section, dense mid-table mux sharing, and connectivity/RF tail section make the file easier to study by subsystem bands rather than by raw pin number.
