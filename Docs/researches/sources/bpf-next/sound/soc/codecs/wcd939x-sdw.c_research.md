# Research: sources/bpf-next/sound/soc/codecs/wcd939x-sdw.c

Source group: `group-004330-3a1ef95af8fb`
Grouped report: `Docs/researches/groups/group-004330-3a1ef95af8fb_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd939x-sdw.c`
- **Purpose:** SoundWire slave-side transport driver for WCD9390/WCD939x. It provides per-slave channel/port topology, regmap configuration for the TX-side CSR space, stream add/remove hooks, interrupt bridging, and runtime PM cache management.
- **Important symbols/configuration:**  
  - `wcd939x_sdw_rx_ch_info[]` and `wcd939x_sdw_tx_ch_info[]` map logical audio functions to SoundWire ports/channel masks.  
  - `wcd939x_{rx,tx}_dpn_prop[]` describe each data port’s capabilities (`SDW_DPN_SIMPLE`, min/max channels, `simple_ch_prep_sm`).  
  - `wcd939x_sdw_hw_params()` builds the active `sdw_stream_config` from accumulated `port_config[]` masks, counts active channels/ports, sets direction and frame rate, then calls `sdw_stream_add_slave()`.  
  - `wcd939x_defaults[]` plus `wcd939x_{readable,writeable,volatile}_register()` define a large regmap model for the TX/CSR device, with `REGCACHE_MAPLE` caching.  
  - `wcd9390_interrupt_callback()` forwards SoundWire out-of-band interrupts into the codec’s nested IRQ domain through shared helper `wcd_interrupt_callback()`.
- **Dependencies:** Linux SoundWire core/register helpers, regmap, runtime PM, component framework, and shared Qualcomm helper functions/macros from `wcd-common.h` and `wcd939x.h` (`wcd_update_status`, `wcd_bus_config`, `wcd_sdw_component_ops`, register constants).
- **Integration role:**  
  - Serves as the lower transport/component piece that the aggregate codec driver binds to. `component_add(dev, &wcd_sdw_component_ops)` exposes the slave to the master codec.  
  - TX-side slaves also own the actual regmap via `devm_regmap_init_sdw()`, which the aggregate driver later reuses as the main CSR interface.  
  - Runtime suspend/resume is cache-oriented only: cache-only on suspend, sync on resume.
- **Risks / tricky areas:**  
  - `wcd939x_sdw_hw_params()` initializes `ch_count` to `1` and then increments for each set bit; that makes channel counting non-obvious and worth verifying against SoundWire expectations.  
  - TX channel map assigns both `WCD939X_MBHC` and `WCD939X_DMIC2` to `BIT(2)` on `WCD939X_DMIC_0_3_MBHC_PORT`; this is probably intentional multiplexing, but it is an important shared-resource constraint.  
  - The register-access whitelist is massive and hand-maintained; drift between defaults, readable/writeable sets, and actual hardware revisions would be hard to spot.
- **Study notes:** Read this file as the transport half of a split driver: first the port/channel topology, then `probe()` setup, then the regmap access model. The exported `*_sdw_*` functions are the narrow interface consumed by the aggregate codec.
