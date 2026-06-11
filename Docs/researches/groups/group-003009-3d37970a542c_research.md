## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8183.h`

- Purpose: defines `mtk_pins_mt8183[]`, the MT8183 SoC pin-mux/interrupt description table used by the MediaTek pinctrl driver.
- Important symbols/configuration: `MTK_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, and `DRV_GRP4` populate one `struct mtk_pin_desc` per pad. This file uses a non-`const` `static struct mtk_pin_desc` and covers `GPIO0` through `GPIO191`.
- Dependencies: entirely macro-driven from `pinctrl-paris.h`; function-name strings here are the visible ABI between DT/pinctrl users and the driver.
- Integration role: maps each physical pad to GPIO mode plus alternate functions for SPI, I2S/TDM/PCM, UART, modem, JTAG, SD/UFS, display, RF/BPI, power-management, and debug-monitor signals.
- Risks: this is hand-maintained data, so string typos or wrong mux numbers would silently misroute hardware. The tail EINT mappings are visibly non-linear: pins `171-191` map to reordered EINT IDs rather than matching pin numbers, which is easy to break during updates.
- Study notes: unlike newer headers here, every pin stays on `DRV_GRP4` and there are no `DRV_FIXED` placeholder pads. The late-pin EINT remap is the main thing worth double-checking when comparing SoC revisions.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8186.h`

- Purpose: declares `static const struct mtk_pin_desc mtk_pins_mt8186[]`, the MT8186 pin database for the generic MediaTek pinctrl core.
- Important symbols/configuration: same macro pattern as MT8183, but this table is `const` and introduces `DRV_FIXED` entries with `MTK_FUNCTION(0, NULL)` for `GPIO185` through `GPIO196`.
- Dependencies: depends on `pinctrl-paris.h` for descriptor macros and type definitions; consumers must use the exact alternate-function strings defined here.
- Integration role: describes muxing for audio (`I2S`, `PCM`, `TDM`), SPI/spinor, UART/JTAG, USB/IDDIG/VBUS, display (`DSI`, `DPI`), camera clocks, SCP/SSPM/ADSP/CONN subsystems, PWRAP, and SPMI.
- Risks: sparse EINT numbering appears near the fixed tail (`GPIO185+` use EINT IDs `197-208`), so code must not assume pin number equals EINT number. `DRV_FIXED` plus `NULL` function names also means generic enumeration code must tolerate non-muxable placeholder pads.
- Study notes: naming is closer to plain peripheral labels than MT8188/8189, but `dbg_mon_*` strings are lowercase here. This file is a useful midpoint between older flat tables and newer SoCs with more explicit domain encoding.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8188.h`

- Purpose: provides `mtk_pins_mt8188[]`, the MT8188-specific pad/function catalog for the MediaTek pinctrl subsystem.
- Important symbols/configuration: `GPIO0` through `GPIO189` are described; `GPIO177-189` are `DRV_FIXED` placeholders with `MTK_FUNCTION(0, NULL)`. Function names now embed direction/domain/bank hints such as `O_`, `I0_`, `I1_`, `B0_`, and `B1_`.
- Dependencies: still fully driven by `pinctrl-paris.h`; the richer naming convention is data-only here, but downstream users must match these exact strings.
- Integration role: much broader SoC fabric coverage than older files, including HDMI/eDP/DP, GbE, PCIe, USB multi-port signals, APU/VPU/IPU/MCUPM/SCP/SSPM JTAG routes, multiple SPI masters, TDM/I2S/DMIC/SPDIF audio, PWRAP, and sensor/power-good lines.
- Risks: the encoded naming scheme is dense and easy to mis-edit because semantic meaning is pushed into strings instead of separate metadata. The `DRV_FIXED` tail again requires callers to handle reserved pads. The closing `#endif` comment does not exactly match the include guard name, which is harmless but shows this file is data-heavy and easy to drift.
- Study notes: MT8188 is the clearest example here of MediaTek moving toward domain-aware signal names. Compare it with MT8186 if you want to see how naming complexity grew without changing the underlying descriptor pattern.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8189.h`

- Purpose: defines both `mtk_pins_mt8189[]` and `eint_pins_mt8189[]`, making MT8189 the only file in this set with a separate explicit EINT routing table.
- Important symbols/configuration: pin descriptors cover `GPIO0` through `GPIO210`; `GPIO183-210` are `DRV_FIXED`/`NULL` placeholders, while `GPIO182` is a real pad with `NO_EINT_SUPPORT`. The extra `MTK_EINT_PIN(...)` array supplies per-pin EINT-bank/line metadata beyond the simpler `MTK_EINT_FUNCTION(...)` embedded in each pin.
- Dependencies: depends on `pinctrl-paris.h` for both pin and EINT macros. The visible function naming mixes VLP/VCORE domains, VADSP, GBE, SCP, SSPM, APU/IPU/MCUPM JTAG, UFS/PCIe/USB, and RF/BPI signals.
- Integration role: this header looks like a newer-generation SoC description where GPIO muxing and interrupt routing are no longer representable by one flat per-pin tuple alone; the second table likely feeds EINT controller setup.
- Risks: there are now two coupled sources of truth that must stay aligned by pin number. The `eint_pins_mt8189[]` table also has a varying final flag (`0` or `1`) for selected pins, so consumers cannot assume uniform interrupt capabilities. `NO_EINT_SUPPORT` on a live functional pin (`GPIO182`) is another edge case generic code must handle.
- Study notes: this is the best file here for understanding how MediaTek models domain-split pads and non-trivial interrupt routing. If you are tracing EINT behavior, use this header before the older SoCs because it exposes the routing structure directly.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8192.h`

- Purpose: declares `mtk_pins_mt8192[]`, a large MT8192 mux table spanning `GPIO0` through `GPIO227`.
- Important symbols/configuration: unlike the earlier mostly uniform tables, this one mixes `DRV_GRP4` and `DRV_GRP0`, so electrical-drive grouping is part of the per-pin data. `GPIO206-219` explicitly use `NO_EINT_SUPPORT`, while `GPIO220-227` are GPIO-only descriptors with EINT IDs continuing at `208+`.
- Dependencies: same `pinctrl-paris.h` macro layer; all visible behavior is encoded as string + mux-index data.
- Integration role: covers a very broad peripheral surface: many I2S/TDM/PCM paths, SPI variants, SD/eMMC, modem SIM/JTAG/UART, BPI RF control, MIPI sideband pins, PWRAP, RTC/watchdog, display DPI/DSI, audio serial links, and multiple debug/JTAG endpoints.
- Risks: mixed drive groups and unsupported-EINT pads mean callers cannot treat the table as a uniform GPIO list. There are also visible duplicate function labels on some pins, such as `GPIO34` and `GPIO109`, so tooling should not assume per-pin function strings are unique or one-to-one.
- Study notes: MT8192 is a good contrast case for three things: mixed drive-strength groups, many shared debug/JTAG escape paths, and “real pad but no EINT” cases. It is also the most obviously dense data table here, so review changes with generated diffs or validation tooling rather than by eye alone.
