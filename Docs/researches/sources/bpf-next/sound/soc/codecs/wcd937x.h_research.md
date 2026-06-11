# Research: sources/bpf-next/sound/soc/codecs/wcd937x.h

Source group: `group-004329-a0a281c7a78c`
Grouped report: `Docs/researches/groups/group-004329-a0a281c7a78c_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd937x.h`
- Purpose: Shared register map and interface header for the WCD937x codec family. It defines CSR addresses, bit masks, IRQ IDs, SoundWire port/channel enums, and the `wcd937x_sdw_priv` structure used by both the SDW child driver and the aggregate codec driver.
- Important symbols/configuration: Register definitions cover analog (`0x3000` range) and digital (`0x3400` range) pages, including MBHC, micbias, PDM watchdog, interrupt, and efuse fields. `enum wcd937x_*_sdw_ports` and `enum wcd937x_*_sdw_channels` define the logical SoundWire topology. `struct wcd937x_sdw_priv` stores per-slave stream state, enabled-port maps, master channel map, direction, regmap, and shared backpointer.
- Dependencies: Includes SoundWire core types and `wcd-common.h`; function prototypes expose SDW helpers conditionally under `CONFIG_SND_SOC_WCD937X_SDW`, with inline `-EOPNOTSUPP` fallbacks otherwise.
- Integration role: This header is the contract between the SDW transport driver and the main codec driver. The register/bitfield macros are also the ABI used by regmap, DAPM handlers, MBHC callbacks, and IRQ setup in `wcd937x.c`.
- Risks: There are duplicate macro definitions (`WCD937X_MICB_DISABLE`, `WCD937X_MICB_ENABLE`, `WCD937X_MICB_PULL_UP`, `WCD937X_AUXPA_CLK_EN_MASK`), which is harmless when values match but weakens header hygiene. The exported SDW API surface declares `wcd937x_sdw_free()` and `wcd937x_sdw_set_sdw_stream()`, but only `wcd937x_sdw_hw_params()` is visible in the paired SDW source shown here. The RX channel enum order puts `WCD937X_DSD_R` before `WCD937X_DSD_L`, while the visible RX channel table in `wcd937x-sdw.c` lists `DSD_L` then `DSD_R`; any code indexing `ch_info[]` by enum value should be checked carefully.
- Study notes: Use this file as the map when reading `wcd937x.c`: most magic numbers there are register/field names from here, especially MBHC bitfields, micbias mode values, PDM watchdog masks, and IRQ numbering.
