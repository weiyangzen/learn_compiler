# Research: sources/bpf-next/sound/soc/codecs/wcd938x-sdw.c

Source group: `group-004329-a0a281c7a78c`
Grouped report: `Docs/researches/groups/group-004329-a0a281c7a78c_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd938x-sdw.c`
- Purpose: SoundWire slave driver for WCD938x, serving as a close relative/reference implementation to WCD937x. It provides SDW channel maps, port capabilities, TX-side regmap access, exported stream helpers, interrupt bridging, probe/remove, and runtime PM.
- Important symbols/configuration: `wcd938x_sdw_rx_ch_info[]`/`wcd938x_sdw_tx_ch_info[]` define the topology; `wcd938x_dpn_prop[]` advertises five simple DPNs; `wcd938x_sdw_hw_params()`, `wcd938x_sdw_free()`, and `wcd938x_sdw_set_sdw_stream()` form the SDW stream helper API; `wcd938x_regmap_config` is driven by a very large defaults table plus explicit readable/writeable/volatile filters.
- Dependencies: Same SoundWire/regmap/component/PM stack as the 937x SDW driver, plus shared helpers from `wcd938x.h` and `wcd-common.h`. This variant also sets `.bus_config = wcd_bus_config` in `sdw_slave_ops`, which is not present in the visible WCD937x SDW file.
- Integration role: TX instances own the CSR regmap and wake capability, RX/TX both register as components, and the aggregate codec driver is expected to consume the `drvdata`/regmap later. This file is also a useful comparative baseline because it exposes the full SDW helper trio instead of only `hw_params`.
- Risks: `wcd938x_readonly_register()` marks `WCD938X_DIGITAL_INTR_CLEAR_{0,1,2}` as read-only, while `wcd938x_regmap_irq_chip` in a paired driver would need to write those as ACK registers; that classification is worth validating. As in the 937x path, `ch_count` starts at `1` before counting enabled channel bits, so the intended SDW convention should be confirmed. Only TX creates a regmap, so any attempt to use register I/O from RX-side state would be invalid.
- Study notes: Compared with `wcd937x-sdw.c`, this file shows the same architectural pattern but with a richer exported API and a different CSR surface. It is useful for spotting family-level conventions versus 937x-specific behavior, especially around stream setup, regmap policy, and interrupt plumbing.
