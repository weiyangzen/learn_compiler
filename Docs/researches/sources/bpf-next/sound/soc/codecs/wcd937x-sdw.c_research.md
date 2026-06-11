# Research: sources/bpf-next/sound/soc/codecs/wcd937x-sdw.c

Source group: `group-004329-a0a281c7a78c`
Grouped report: `Docs/researches/groups/group-004329-a0a281c7a78c_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd937x-sdw.c`
- Purpose: SoundWire slave-side glue for WCD937x. It defines RX/TX channel-to-port maps, SoundWire data-port capabilities, TX-side CSR regmap policy, interrupt bridging, probe/remove, and runtime PM for the SDW subdevices.
- Important symbols/configuration: `wcd937x_sdw_rx_ch_info[]` and `wcd937x_sdw_tx_ch_info[]` map logical codec channels to SDW ports and bitmasks; `wcd937x_dpn_prop[]` advertises five simple DPNs; `wcd937x_sdw_hw_params()` converts enabled `port_config[]` entries into `sdw_stream_add_slave()` arguments and sets `frame_rate`, `direction`, and `type`.
- Dependencies: Linux SoundWire core (`sdw_slave`, `sdw_stream_add_slave`), regmap/regcache, ASoC component framework, DT properties (`qcom,tx-port-mapping`, `qcom,rx-port-mapping`, `qcom,*-channel-mapping`), and shared helpers/types from `wcd937x.h` plus external callbacks like `wcd_update_status`, `wcd_interrupt_callback`, and `wcd_sdw_component_ops`.
- Integration role: This driver is the per-slave half of the larger WCD937x codec. TX instances own the CSR regmap (`devm_regmap_init_sdw()`), cache it until enumeration, and export it to the aggregate codec via `drvdata`; both RX and TX instances register as components and attach an IRQ-domain-backed out-of-band interrupt callback.
- Risks: `wcd937x_sdw_hw_params()` starts `ch_count` at `1` and then increments per set bit, so the counting convention is non-obvious and worth verifying against SDW expectations. The port/channel mapping logic depends heavily on DT array sizes and implicit index conventions. Only TX builds a regmap; any RX path assuming direct register access here would be wrong.
- Study notes: The large `wcd937x_defaults[]` plus `readable/writeable/volatile` filters are the ABI surface for CSR access and cache behavior. Probe-time DT parsing also seeds `master_ch_mask` into `ch_info[]`, which later drives channel-map reporting from the main codec driver.
