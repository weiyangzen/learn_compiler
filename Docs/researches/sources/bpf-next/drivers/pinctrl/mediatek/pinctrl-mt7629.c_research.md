# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7629.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7629.c`
- Purpose: MT7629 Moore-style pinctrl description for a smaller 79-pin router SoC, covering muxing, pinconf register maps, EINT, and platform driver registration.
- Important symbols/configuration: `mt7629_pin_*_range[]` use a regular per-bank layout for mode/dir/di/do/IES/SMT/pull/drive/TDSEL/RDSEL; `mt7629_pins[]` lists 79 pads; `mt7629_groups[]` expose LED, I2C, SPI, UART, MDIO, PCIe, PWM, Wi-Fi, and flash pinsets; `mt7629_data` uses `_rev1` bias/drive helpers with `ies_present = true`.
- Dependencies: uses `pinctrl-moore.h`, the MediaTek default register bases, `mtk_moore_pinctrl_probe()`, and OF compatible `"mediatek,mt7629-pinctrl"`.
- Integration role: mostly declarative DT-facing mux metadata for Ethernet LEDs, Wi-Fi front-end pins, shared flash/SPI wiring, and common peripheral buses.
- Risks: `mt7629_wf0_2g_pins[]` has 9 pins but `mt7629_wf0_2g_funcs[]` shows only 8 function entries, which is a direct array-length mismatch in a group definition. As elsewhere, SPI/SNFI and several UART/I2C/GPHY LED groups reuse the same pads, so DT selection is mutually exclusive by design.
- Study notes: this file is structurally closer to MT7622 than to MT798x: one base-name set, no custom pull-type table, no probe-time quirk handling.
