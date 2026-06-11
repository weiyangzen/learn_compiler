# Research: sources/bpf-next/sound/soc/codecs/wcd939x.h

Source group: `group-004331-e3625faf9469`
Grouped report: `Docs/researches/groups/group-004331-e3625faf9469_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd939x.h`
- Purpose: register ABI/header contract for WCD939x, defining the codec CSR map, field masks, SoundWire port/channel IDs, and the shared `struct wcd939x_sdw_priv` used by the main codec driver and SoundWire helper implementation.
- Important contents: thousands of `#define`s covering analog, digital, MBHC, compander, watchdog, efuse, and interrupt registers; these are the hardware-facing vocabulary used almost everywhere in `wcd939x.c`.
- SoundWire configuration is centralized here: `enum wcd939x_tx_sdw_ports`, `enum wcd939x_tx_sdw_channels`, `enum wcd939x_rx_sdw_ports`, and `enum wcd939x_rx_sdw_channels` define the logical channel-to-port namespace used by port enable controls and runtime stream setup.
- `struct wcd939x_sdw_priv` is the key integration object for slave drivers: it stores the `sdw_slave`, stream config/runtime, per-port `sdw_port_config[]`, channel metadata pointer, port enable bitmap, active-port count, IRQ domain hook, regmap, and backpointer to `wcd939x_priv`.
- Conditional helper declarations expose `wcd939x_sdw_free()`, `wcd939x_sdw_set_sdw_stream()`, and `wcd939x_sdw_hw_params()` when `CONFIG_SND_SOC_WCD939X_SDW` is enabled, otherwise inline stubs return `-EOPNOTSUPP`.
- Integration role: this header is both register documentation and the ABI boundary between the master codec logic and SoundWire-specific transport code, so changes here ripple across control definitions, DAPM sequencing, and stream setup.
- Risks: the register namespace is large and dense, making mask/register mixups easy. There is also at least one duplicated macro definition (`WCD939X_CDC_ANA_CLK_CTL_ANA_TX_DIV2_CLK_EN` appears twice), which is harmless here but a maintenance smell.
- Study notes: read it as a register map grouped by hardware block. The most useful subsets for understanding `wcd939x.c` are MBHC registers, RX/TX clock controls, interrupt registers, micbias registers, and the SoundWire enums/`wcd939x_sdw_priv`.
