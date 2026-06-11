## `sources/bpf-next/sound/soc/tegra/tegra210_admaif.c`
- Purpose: ASoC ADMAIF front-end driver for Tegra210/Tegra186/Tegra264. It exposes one DAI per ADMAIF channel, sets up DMA FIFO addresses, programs CIF/packing format, and toggles channel enable/reset around PCM triggers.
- Important symbols/config: `CH_REG`/`CH_TX_REG`/`CH_RX_REG` compute per-channel register addresses; `REG_DEFAULTS` and `ADMAIF_REG_DEFAULTS` generate regcache defaults; `tegra_admaif_wr_reg`/`rd_reg`/`volatile_reg` define the regmap access window from SoC metadata; `tegra_admaif_hw_params()` maps ALSA format to CIF bits and pack mode; `tegra_admaif_start()`/`stop()` drive enable, status polling, and soft reset.
- Dependencies/integration: Uses `regmap`, runtime PM/regcache, `snd_dmaengine_pcm_trigger`, `tegra_set_cif`/`tegra264_set_cif` from `tegra_cif.h`, DMA helpers from `tegra_pcm.h`, and bandwidth management via `tegra_isomgr_adma_setbw()`/register/unregister. `of_match` selects SoC-specific channel counts, register bases, component drivers, and DAI tables.
- Risks: `tegra_admaif_set_pack_mode()` return value is ignored in `hw_params()`. Probe assumes `dma-names` is ordered as capture/playback pairs per channel; a DT mismatch breaks channel setup. The driver starts with regcache in cache-only mode and writes `GLOBAL_ENABLE` before runtime PM is enabled, so studying resume/sync ordering is important when debugging first-use behavior.
- Study notes: Mixer controls only cache mono/stereo conversion choices in RAM; hardware sees them when `hw_params()` programs the CIF. The DAI/control arrays scale mechanically from 10 to 20 to 32 channels, making this file mostly a template parameterized by `tegra_admaif_soc_data`.

## `sources/bpf-next/sound/soc/tegra/tegra210_admaif.h`
- Purpose: Register/bitfield header for ADMAIF plus the private driver state shared by all supported Tegra generations.
- Important symbols/config: Per-SoC layout constants (`*_LAST_REG`, `*_CHANNEL_COUNT`, `*_TX_BASE`, `*_RX_BASE`, `*_GLOBAL_BASE`, `*_MAX_CHANNEL`), RX/TX/global register offsets, pack/enable/reset bits, and large tables of FIFO/CIF reset defaults used to seed regcache.
- Dependencies/integration: Defines `struct tegra_admaif_soc_data` and `struct tegra_admaif`, which let `tegra210_admaif.c` switch register maps/components/DAI counts by DT compatible instead of by `if` ladders.
- ABI/binary relevance: The base/stride/default constants are the hardware contract for register programming and DMA FIFO placement; the per-generation defaults are especially relevant for bring-up and regcache sync behavior.
- Study notes: `DATA_*BIT` and `ADMAIF_*_PATH` enums are small but central: the `.c` file uses them to choose pack mode and pick the mono/stereo conversion arrays.

## `sources/bpf-next/sound/soc/tegra/tegra210_adx.c`
- Purpose: ASoC driver for ADX, the 1-to-4 audio demultiplexer block. It programs CIFs, maintains a configurable byte-routing map in on-chip RAM, and exposes per-byte mixer controls.
- Important symbols/config: `tegra210_adx_write_map_ram()` pushes `map[]` and `byte_mask[]` into CFG RAM and byte-enable registers; `tegra210_adx_startup()` enforces idle state then soft-resets the block; `tegra210_adx_set_audio_cif()` validates channels/format and calls `tegra_set_cif` or `tegra264_set_cif`; `tegra210_adx_get/put_byte_map()` treat control value `256` as “disabled” via `byte_mask`.
- Dependencies/integration: Uses `regmap`, ASoC DAPM widgets/routes, CIF helpers from `tegra_cif.h`, and SoC metadata from `tegra210_adx_soc_data`. Runtime resume restores cached registers and rewrites RAM, which is essential because the mapping lives outside normal regcache coverage.
- Risks: Probe mutates the global `tegra210_adx_dais[]` template at `TEGRA_ADX_IN_DAI_ID` even though the array order is `IN_DAI, OUT_DAI(1..4)`; that index/value pairing is worth verifying carefully. Tegra264 adds only the extra controls dynamically, so understanding which controls come from `.controls` versus `component_probe()` matters during UI/debug work. The file also contains duplicated `STREAM_ROUTES`/`ADX_ROUTES` macro definitions, which is harmless here but noisy for maintenance.
- Study notes: Tegra210 defaults expose byte-map controls `0..63`; Tegra264 extends that with `64..127`, matching the larger RAM depth and channel width defined in the header.

## `sources/bpf-next/sound/soc/tegra/tegra210_adx.h`
- Purpose: Register/field definitions and private structs for the ADX driver.
- Important symbols/config: RX/TX/CFG-RAM register offsets, soft-reset and RAM-control bits, `TEGRA210_ADX_RAM_DEPTH` vs `TEGRA264_ADX_RAM_DEPTH`, byte-mask counts, max channel counts, and `TEGRA_ADX_IN_DAI_ID`.
- Dependencies/integration: `struct tegra210_adx_soc_data` carries the regmap config, extra control table, RAM geometry, and CYA offset; `struct tegra210_adx` stores the live regmap plus the RAM image (`map`) and enable masks.
- ABI/binary relevance: The RAM depth, byte-mask count, and register offsets determine how many routing entries userspace can program and where those entries land in hardware.
- Study notes: The Tegra264 CFG-RAM block is shifted by `TEGRA264_ADX_CYA_OFFSET`, which is why the `.c` file consistently adds `cya_offset` when touching CFG RAM registers.

## `sources/bpf-next/sound/soc/tegra/tegra210_ahub.c`
- Purpose: Top-level AHUB/XBAR routing driver. It defines the crossbar-facing DAIs, DAPM widgets/routes, and mux controls that connect ADMAIF/I2S/DMIC/AMX/ADX/MIXER/ASRC/OPE/etc. across multiple Tegra generations.
- Important symbols/config: `tegra_ahub_get_value_enum()` and `tegra_ahub_put_value_enum()` translate human-readable mux selections into bit positions spread across multiple XBAR register parts; large `*_ahub_dais`, `*_ahub_mux_texts`, `*_ahub_mux_values`, widget arrays, and route macros describe the topology; SoC-specific `*_wr_reg()` functions restrict valid XBAR registers for regmap.
- Dependencies/integration: This file is the integration hub for the other Tegra audio blocks. It registers an ASoC component with many DAIs, gates the AHUB clock in runtime PM, and calls `of_platform_populate()` so child platform devices for the actual I/O blocks can bind underneath the AHUB DT node.
- Risks: The topology is almost entirely macro-generated, so name/value mismatches are easy to introduce and hard to review. `tegra234_ahub_component` reuses the Tegra186 route table, so route correctness depends on widget naming compatibility rather than a dedicated t234 route set. Probe order and child-node population matter because the route graph spans many independently bound subdrivers.
- Study notes: `put_value_enum()` is worth tracing in detail: it computes the destination register part, zeroes all other parts, and invokes DAPM power updates per changed register, which is the core of how routing changes propagate into power state.

## `sources/bpf-next/sound/soc/tegra/tegra210_ahub.h`
- Purpose: Macro-heavy AHUB/XBAR definition header that encodes register layout, mux numbering, and code-generation helpers for controls/widgets/DAIs.
- Important symbols/config: Per-SoC XBAR part sizes and masks, max register calculations, `MUX_REG()`/`MUX_VALUE()`, `SOC_VALUE_ENUM_WIDE*` helpers, `MUX_ENUM_CTRL_DECL*` families, and the `WIDGETS`, `TX_WIDGETS`, and `DAI` generator macros.
- Dependencies/integration: The `.c` file relies on these macros to emit hundreds of mux controls and DAPM endpoints without hand-writing each one. `struct tegra_ahub_soc_data` supplies the per-SoC masks and register-part count that `tegra_ahub_get/put_value_enum()` use at runtime.
- ABI/binary relevance: The mux value encoding (`1 + bit + npart*32`) is the wire format between the enum tables and the register-part logic; changing it would break all route tables.
- Study notes: `mask[TEGRA_XBAR_UPDATE_MAX_REG]` is sized to the Tegra264 maximum, so smaller SoCs simply populate the leading entries and set `reg_count` accordingly.

## `sources/bpf-next/sound/soc/tegra/tegra210_amx.c`
- Purpose: ASoC driver for AMX, the 4-to-1 audio multiplexer block. It configures RX/TX CIFs, restores RAM-based byte maps, and optionally enables auto-disable behavior on newer SoCs.
- Important symbols/config: `tegra210_amx_write_map_ram()` restores mapping RAM and output byte-enable masks; `tegra210_amx_startup()` waits for idle then soft-resets; `tegra210_amx_in_hw_params()` optionally programs per-input frame-period/auto-disable registers and then configures the RX CIF; runtime resume forces `RX_DEP` to `TEGRA210_AMX_WAIT_ON_ANY`.
- Dependencies/integration: Uses `tegra_cif.h` for CIF programming, `regmap` for register/CFG-RAM access, DAPM for the RX1..RX4 -> TX signal graph, and SoC metadata for larger Tegra264 RAM/control ranges.
- Risks: Probe mutates the global `tegra210_amx_dais[]` template only at `TEGRA_AMX_OUT_DAI_ID` and only for `capture.channels_max`; if wider channel support is expected on both directions, this is a detail to verify. Like ADX, the byte-map controls use `256` as a sentinel “disabled” value, so the real hardware state is split across `map[]` and `byte_mask[]`.
- Study notes: The key SoC difference is not the control flow but the register window: Tegra194/Tegra264 add frame-period and auto-disable registers, while Tegra264 also doubles RAM depth and byte-mask count.

## `sources/bpf-next/sound/soc/tegra/tegra210_amx.h`
- Purpose: Register and state definition header for AMX.
- Important symbols/config: RX/TX/global/CFG-RAM offsets, Tegra194/Tegra264 auto-disable and frame-period extensions, control field masks, RAM geometry, and `TEGRA_AMX_OUT_DAI_ID`.
- Dependencies/integration: `struct tegra210_amx_soc_data` lets the C driver switch between plain Tegra210, Tegra194 with auto-disable, and Tegra264 with wider channels/extra controls. `struct tegra210_amx` holds the RAM image and byte-enable masks used by the mixer controls.
- ABI/binary relevance: The `reg_offset` and extra frame-period ranges are the hardware-visible difference between SoC variants; they determine where auto-disable programming lands.
- Study notes: `TEGRA210_AMX_WAIT_ON_ALL/ANY` only appear in resume-time control setup, but they explain the driver’s default synchronization policy across the four RX inputs.

## `sources/bpf-next/sound/soc/tegra/tegra210_dmic.c`
- Purpose: ASoC capture driver for the Tegra210 digital microphone interface. It manages the DMIC clock, channel/OSR/polarity settings, optional gain boost, and CIF formatting for capture into AHUB.
- Important symbols/config: `tegra210_dmic_hw_params()` derives DMIC clock as `OSR * sample_rate`, programs `TEGRA210_DMIC_CTRL`, writes LP-filter gain, maps ALSA sample format to CIF audio bits, and sets mono/stereo conversion fields. Mixer controls expose boost gain, channel select, mono/stereo conversion, OSR, and LR polarity.
- Dependencies/integration: Uses the DMIC clock (`clk_dmic`), `regmap`, ASoC DAPM/controls, and `tegra_set_cif()` from `tegra_cif.h`. The DAI pair separates the CIF-facing endpoint from the DAP-facing endpoint; only the DAP DAI implements `hw_params`.
- Risks: `client_bits` is hardcoded to 24-bit in `hw_params()` even when the ALSA format is 16 or 32 bits, so this driver intentionally relies on CIF conversion rather than simple passthrough. There is no SoC variant handling here; only `"nvidia,tegra210-dmic"` is matched in this file.
- Study notes: The reg_defaults preconfigure the LP path as pass-through and use the LP gain register for boost, so “Boost Gain Volume” is really a coefficient write into the filter chain rather than a separate mixer block.

## `sources/bpf-next/sound/soc/tegra/tegra210_dmic.h`
- Purpose: DMIC register/bitfield header plus the small runtime state struct.
- Important symbols/config: TX/global/filter register offsets, control-field shifts/masks for channel select/LR polarity/OSR, `DMIC_OSR_FACTOR`, `DEFAULT_GAIN_Q23`, `MAX_BOOST_GAIN`, and enums for channel mode, OSR, and LR select.
- Dependencies/integration: `struct tegra210_dmic` stores the current control values that the `.c` file publishes through mixer controls and consumes during `hw_params()`.
- ABI/binary relevance: The filter/gain register offsets and control bit positions are the hardware programming ABI for capture behavior.
- Study notes: Because the driver struct is simple and per-instance values are all software-cached, this header is the best place to understand which user controls persist independently of the active stream.

## `sources/bpf-next/sound/soc/tegra/tegra210_i2s.c`
- Purpose: ASoC driver for Tegra I2S controllers on Tegra210 and Tegra264. It handles DAI format selection, bit clock programming, CIF conversion, TDM slot masks, FIFO thresholds, and DAPM-based reset/enable sequencing.
- Important symbols/config: `tegra210_i2s_set_fmt()` maps ASoC DAI format/provider/inversion flags onto hardware control bits and data offset rules; `tegra210_i2s_set_timing_params()` computes BCLK, channel bit count, and TDM slot programming; `tegra210_i2s_sw_reset()` preserves/restores CIF and control registers across per-stream soft reset; `tegra210_parse_client_convert()` reads DT graph endpoint conversion hints and overrides client channels/sample format.
- Dependencies/integration: Uses `clk_i2s` and optional `clk_sync_input`, `regmap`, `simple_card_utils` graph parsing, and `tegra_set_cif`/`tegra264_set_cif`. The driver registers CIF-facing and DAP-facing DAIs and participates in AHUB routing through the standard XBAR route names.
- Risks: The playback conversion control labels appear swapped in `tegra210_i2s_controls`: “Playback Stereo To Mono” is wired to the mono-to-stereo getters/setters and vice versa. Probe mutates the shared `tegra210_i2s_dais[]` template for every instance, which is common in older ASoC drivers but makes per-instance capability differences easy to miss. Right-justified mode depends on `bclk_ratio`/sample size to set data offset later in `hw_params()`, so format bugs can look like timing bugs.
- Study notes: Tegra264 is not just “more channels”; it shifts TX/global register bases, widens slot masks to 32 bits, changes FSYNC-width field placement, and adds FIFO access-mode/PIO-status registers, all abstracted through `tegra_i2s_soc_data`.

## `sources/bpf-next/sound/soc/tegra/tegra210_i2s.h`
- Purpose: Register, bitfield, and state definitions for the I2S driver across Tegra210 and Tegra264.
- Important symbols/config: RX/TX/global register maps for both SoCs, control/timing/reset bit definitions, FIFO depth and default threshold, slot-mask defaults, per-SoC TX/control offsets, and `struct tegra_i2s_soc_data` / `struct tegra210_i2s`.
- Dependencies/integration: The `.c` file uses `soc_data` to hide Tegra264 layout differences while reusing the same control flow. The state struct tracks DT-derived client conversion, mixer-controlled mono/stereo conversion, loopback, BCLK ratio, slot masks, and cached DAI format.
- ABI/binary relevance: Offsets like `TEGRA264_I2S_TX_OFFSET` and `TEGRA264_I2S_CTRL_OFFSET` are essential to understand why the same logic can target two different register layouts safely.
- Study notes: `I2S_RX_PATH`/`I2S_TX_PATH` index the software-cached conversion settings, which explains why the driver has separate playback and capture conversion controls even though both eventually program CIF registers.
