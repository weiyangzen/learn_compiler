# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6779.h

Source group: `group-003007-862eb58f0b76`
Grouped report: `Docs/researches/groups/group-003007-862eb58f0b76_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6779.h`
- Purpose: large Paris-style pin map for MT6779, covering pins `0..209` and exposing a wide cross-section of multimedia, modem, connectivity, storage, and debug muxing.
- Important symbols/configuration: `static const struct mtk_pin_desc mtk_pins_mt6779[]`; uses `DRV_GRP4` and `DRV_GRP0`; mux options include SPI buses A/B, multiple I2S/TDM/PCM paths, UFS helper pins, BPI/RFIC buses, MIPI controls, AUD/VOW lines, PWRAP, keypad, MSDC, multiple JTAG domains, and connectivity control pins. EINT support is mostly sequential until special-purpose pins switch to `NO_EINT_SUPPORT`.
- Dependencies: `"pinctrl-paris.h"` only.
- Integration role: the SoC-specific data table consumed by the MT6779 Paris pinctrl driver to advertise all valid mux functions and interrupt-capable GPIOs.
- Risks: there are a few visible data-quality hotspots. Pins `203..209` use `MTK_FUNCTION(0, NULL)`, which is unusual and worth validating against expected GPIO naming behavior. The header guard end comment is misspelled as `__PINCTRL-MTK-MT6779_H`, harmless to preprocessing but a sign the file is heavily table-generated or mass-edited. Dense alternates on JTAG/audio/connectivity pins create high regression risk from copy/paste edits.
- Study notes: this table is highly multiplexed around audio/display/connectivity. It is a good reference for how MediaTek reuses pads across debug, modem, and multimedia functions, especially the repeated `UDI`, `SSPM`, `ADSP`, `VPU`, `CONN_*`, and `DBG_MON_*` routes.
