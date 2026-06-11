# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8192.h

Source group: `group-003009-3d37970a542c`
Grouped report: `Docs/researches/groups/group-003009-3d37970a542c_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8192.h`

- Purpose: declares `mtk_pins_mt8192[]`, a large MT8192 mux table spanning `GPIO0` through `GPIO227`.
- Important symbols/configuration: unlike the earlier mostly uniform tables, this one mixes `DRV_GRP4` and `DRV_GRP0`, so electrical-drive grouping is part of the per-pin data. `GPIO206-219` explicitly use `NO_EINT_SUPPORT`, while `GPIO220-227` are GPIO-only descriptors with EINT IDs continuing at `208+`.
- Dependencies: same `pinctrl-paris.h` macro layer; all visible behavior is encoded as string + mux-index data.
- Integration role: covers a very broad peripheral surface: many I2S/TDM/PCM paths, SPI variants, SD/eMMC, modem SIM/JTAG/UART, BPI RF control, MIPI sideband pins, PWRAP, RTC/watchdog, display DPI/DSI, audio serial links, and multiple debug/JTAG endpoints.
- Risks: mixed drive groups and unsupported-EINT pads mean callers cannot treat the table as a uniform GPIO list. There are also visible duplicate function labels on some pins, such as `GPIO34` and `GPIO109`, so tooling should not assume per-pin function strings are unique or one-to-one.
- Study notes: MT8192 is a good contrast case for three things: mixed drive-strength groups, many shared debug/JTAG escape paths, and “real pad but no EINT” cases. It is also the most obviously dense data table here, so review changes with generated diffs or validation tooling rather than by eye alone.
