## `sources/bpf-next/sound/soc/tegra/tegra210_mbdrc.c`
- Purpose: Tegra210 OPE subdriver for multiband dynamic range compression; defines reg defaults, a full default compressor profile (`mbdrc_init_config`), ALSA controls, regmap policy, runtime RAM programming, and DT child-regmap setup.
- Important symbols: `tegra210_mbdrc_write_ram()` streams biquad coefficients into AHUB RAM; `tegra210_mbdrc_controls[]` exposes mode/threshold/ratio/gain/biquad controls; `tegra210_mbdrc_component_init()` pushes defaults into registers and RAM; `tegra210_mbdrc_hw_params()` reloads biquad RAM when mode is not bypass.
- Dependencies/integration: uses `struct tegra210_ope` from `tegra210_ope.h` and its `mbdrc_regmap`; relies on ALSA SoC control helpers, runtime PM, regmap caching, and a DT child node named `dynamic-range-compressor`.
- Risks: threshold packing looks wrong in both `tegra210_mbdrc_threshold_put()` and `tegra210_mbdrc_component_init()` because values are shifted right before applying shifted masks, which would drop higher threshold fields; `fr_factor` is written with the attack mask/shift instead of release fields; biquad coeff `get` returns zeroed buffers rather than reading RAM; suspend/resume restores regcache but does not explicitly preserve MBDRC RAM contents.
- Study notes: repeated per-band registers are normalized through `TEGRA210_MBDRC_FILTER_PARAM_STRIDE`; control handling is split between plain bitfield reads/writes, threshold pack/unpack helpers, and RAM-only biquad programming.

## `sources/bpf-next/sound/soc/tegra/tegra210_mbdrc.h`
- Purpose: register map, bitfield definitions, RAM control constants, band/config structs, and public APIs for the Tegra210 MBDRC block.
- Important symbols: `struct tegra210_mbdrc_band_params` is order-sensitive because it mirrors hardware RAM/register layout; `struct tegra210_mbdrc_config` collects top-level mode plus three band configurations; `TEGRA210_MBDRC_MAX_BIQUAD_STAGES`, `TEGRA210_MBDRC_THRESHOLD_NUM`, and `TEGRA210_MBDRC_RATIO_NUM` size the ABI-visible parameter arrays.
- Dependencies/integration: included by OPE and MBDRC sources; exports `tegra210_mbdrc_regmap_init()`, `tegra210_mbdrc_component_init()`, and `tegra210_mbdrc_hw_params()` for OPE-managed lifecycle.
- Risks: many masks are full-width `0xffffffff << 0`, so callers must already provide width-correct values; the comment explicitly warns that struct element order/size must not change because userspace controls and RAM programming depend on it.
- Study notes: band enum order matches hardware register ordering, so any code iterating bands assumes low/mid/high == register stride order.

## `sources/bpf-next/sound/soc/tegra/tegra210_mixer.c`
- Purpose: Tegra210 audio mixer driver with 10 RX inputs, 5 TX outputs, per-input programmable gain RAM, DAI definitions, DAPM routing, and runtime PM/regcache support.
- Important symbols: `tegra210_mixer_configure_gain()` writes default polynomial coefficients, stored gain, duration parameters, and a done trigger into gain-config RAM; `tegra210_mixer_gain_ctls[]` exposes normal and instant gain controls per RX input; `adder1`..`adder5` plus `tegra210_mixer_routes[]` implement the input-to-output crosspoint mixer.
- Dependencies/integration: uses `tegra_set_cif()` from `tegra_cif.h`; registers as `nvidia,tegra210-amixer`; gain state is cached in `struct tegra210_mixer.gain_value[]` and applied during input `hw_params`.
- Risks: DAI capabilities advertise `SNDRV_PCM_FMTBIT_S8`, but `tegra210_mixer_set_audio_cif()` only accepts S16/S24/S32; runtime suspend/resume restores regcache only, not gain RAM contents, so hardware gain programming may be lost until the next control write or RX `hw_params`; `pm_runtime_get_sync()` return values are ignored.
- Study notes: regmap helpers fold repeated RX/TX register banks back to one base definition using `MIXER_REG_BASE()`; TX DAIs use `dai->id - TEGRA210_MIXER_RX_MAX` to map component DAI ids onto TX register banks.

## `sources/bpf-next/sound/soc/tegra/tegra210_mixer.h`
- Purpose: register offsets, RAM addressing helpers, sizing constants, and small state structs for the Tegra210 mixer block.
- Important symbols: `TEGRA210_MIXER_GAIN_CFG_RAM_ADDR_0` and `_STRIDE` define per-input RAM windows; `NUM_GAIN_POLY_COEFFS`, `NUM_DURATION_PARMS`, `REG_CFG_DONE_TRIGGER`, and `VAL_CFG_DONE_TRIGGER` describe the gain-RAM programming ABI.
- Dependencies/integration: consumed by `tegra210_mixer.c`; `struct tegra210_mixer_gain_params` matches the write order used by `tegra210_mixer_configure_gain()`.
- Risks: the driver depends on these addressing macros being exact because RAM writes are issued as raw offsets rather than named field writes.
- Study notes: RX/TX counts and limits are used both for DAI table sizing and for regmap address normalization.

## `sources/bpf-next/sound/soc/tegra/tegra210_mvc.c`
- Purpose: Tegra210 MVC driver for volume control, mute, curve-type selection, polynomial gain RAM initialization, CIF setup, DAPM wiring, and runtime PM handling.
- Important symbols: `tegra210_mvc_conv_vol()` converts ALSA user volume units into hardware Q24/Q8 depending on `curve_type`; `tegra210_mvc_update_vol()` and `tegra210_mvc_update_mute()` gate changes through `TEGRA210_MVC_SWITCH`; `tegra210_mvc_reset_vol_settings()` reinitializes all channel volumes when curve type changes.
- Dependencies/integration: uses `tegra_set_cif()` and registers as `nvidia,tegra210-mvc`; keeps software copies of channel volumes and `ctrl_value` in `struct tegra210_mvc`.
- Risks: DAI declarations include `S8`, but CIF programming rejects it; several control paths rely on cached software state more than readback, so mismatches after unexpected hardware reset would be hard to detect; `Curve Type` changes are blocked while MVC is enabled, which is correct but easy to trip from userspace sequencing.
- Study notes: master controls are implemented by using channel 0 registers and toggling `TEGRA210_MVC_PER_CHAN_CTRL_EN`; runtime resume rewrites `CTRL` and retriggers the volume switch after regcache sync.

## `sources/bpf-next/sound/soc/tegra/tegra210_mvc.h`
- Purpose: Tegra210 MVC register/bitfield definitions, volume/mute helpers, curve enum, gain-param struct, and per-device software state.
- Important symbols: `TEGRA210_MVC_REG_OFFSET()` and `TEGRA210_MVC_GET_CHAN()` map per-channel registers; `TEGRA210_GET_MUTE_VAL()` extracts packed mute bits; `TEGRA210_MVC_CTRL_DEFAULT` and `TEGRA210_MVC_INIT_VOL_DEFAULT_*` define reset behavior.
- Dependencies/integration: shared by the MVC driver; constants shape userspace control ranges and internal volume encoding.
- Risks: the meaning of stored `volume[]` changes with `curve_type`, so callers must always convert through helper functions rather than interpreting raw cached integers directly.
- Study notes: `NUM_GAIN_POLY_COEFFS` sizes the polynomial coefficient RAM payload written during `hw_params`.

## `sources/bpf-next/sound/soc/tegra/tegra210_ope.c`
- Purpose: top-level Tegra210 OPE driver that owns the main OPE block plus PEQ and MBDRC subblocks, registering one ASoC component and coordinating child regmaps.
- Important symbols: `tegra210_ope_component_probe()` initializes PEQ and MBDRC and then forces the component regmap to the OPE regmap for DAPM correctness; `tegra210_ope_hw_params()` programs RX/TX CIF and invokes `tegra210_mbdrc_hw_params()`; runtime PM save/restore handles all three regmaps and PEQ RAM snapshots.
- Dependencies/integration: depends on `tegra210_peq_*` and `tegra210_mbdrc_*`; probe expects child DT nodes for PEQ and MBDRC and a main compatible `nvidia,tegra210-ope`.
- Risks: the `Data Flow Direction` control only updates `ope->data_dir` in software and never writes `TEGRA210_OPE_DIR`; DAIs advertise mono and `S8`, but `tegra210_ope_set_audio_cif()` rejects channels `< 2` and rejects S8; runtime PM preserves PEQ RAM explicitly but not MBDRC RAM.
- Study notes: this is the integration point to study first for OPE because it explains why one component owns multiple regmaps and how subblocks are surfaced as extra mixer controls.

## `sources/bpf-next/sound/soc/tegra/tegra210_ope.h`
- Purpose: OPE register definitions, main per-device state, and shared helper types/macros used by OPE subdrivers.
- Important symbols: `struct tegra210_ope` holds three regmaps plus PEQ save buffers; `struct tegra_soc_bytes` extends `struct soc_bytes` with a `shift` field used as an AHUB RAM offset; `TEGRA_SOC_BYTES_EXT` builds custom byte/integer controls around that extension.
- Dependencies/integration: included by OPE, PEQ, and MBDRC; `TEGRA_SOC_BYTES_EXT` is the glue that lets PEQ/MBDRC expose multi-register and RAM-backed ALSA controls.
- Risks: the control macro stores a compound literal address in `private_value`, so it assumes static-lifetime semantics of file-scope initializers and careful type discipline.
- Study notes: OPE proper is thin; much of the interesting control-plane machinery actually lives in this shared header.

## `sources/bpf-next/sound/soc/tegra/tegra210_peq.c`
- Purpose: Tegra210 OPE parametric equalizer subdriver with default coefficients/shifts, RAM read/write helpers, ALSA controls, regmap policy, and DT child-regmap setup.
- Important symbols: `biquad_init_gains[]` and `biquad_init_shifts[]` seed all PEQ channels; `tegra210_peq_ram_get()/put()` expose channel RAM contents as ALSA controls; `tegra210_peq_save()` and `tegra210_peq_restore()` are called from OPE runtime PM.
- Dependencies/integration: uses `struct tegra210_ope` and its `peq_regmap`; DT child node must be named `equalizer`; controls are added onto the parent OPE component.
- Risks: `biquad_coeff_buffer` is a single global static buffer with no locking; `tegra210_peq_save()`/`restore()` iterate channels but reuse the same destination/source pointers, so only one per-channel buffer is actually retained in `struct tegra210_ope`, implying suspend/resume cannot preserve distinct per-channel PEQ state; RAM-backed controls bypass regcache semantics.
- Study notes: PEQ parameter controls use integer arrays rather than byte blobs, unlike MBDRC; regmap marks RAM data registers as precious to avoid cache/readback corruption.

## `sources/bpf-next/sound/soc/tegra/tegra210_peq.h`
- Purpose: PEQ register definitions, RAM constants, size formulas, and exported APIs for regmap init, component init, and suspend/resume save-restore.
- Important symbols: `TEGRA210_PEQ_GAIN_PARAM_SIZE_PER_CH` and `TEGRA210_PEQ_SHIFT_PARAM_SIZE_PER_CH` define the ABI size of RAM payloads per channel; `TEGRA210_PEQ_BIQUAD_INIT_STAGE` sets the default active stage count.
- Dependencies/integration: shared between OPE and PEQ; sizing constants are used directly in RAM programming loops and cache buffers.
- Risks: any change to stage-count or per-channel payload formulas would ripple into control counts, save buffers, and runtime RAM offsets.
- Study notes: PEQ uses separate RAM windows for gains and shifts, each with its own control/data register pair.

## `sources/bpf-next/sound/soc/tegra/tegra210_sfc.c`
- Purpose: Tegra210 sample-frequency-converter driver with a large built-in coefficient database, rate-index mapping, CIF setup, mono/stereo conversion controls, DAPM-triggered RAM programming, and runtime PM.
- Important symbols: `tegra210_sfc_rates[]` enumerates supported sample rates; `coef_addr_table[][]` maps input/output rate indices to one of many 64-word coefficient tables, `NULL` for bypass, or `-EOPNOTSUPP` sentinel for unsupported pairs; `tegra210_sfc_write_coeff_ram()` loads the selected table and enables coefficient RAM.
- Dependencies/integration: uses `tegra_set_cif()` and registers as `nvidia,tegra210-sfc`; RX `startup` clears coefficient enable and soft-resets, RX/TX `hw_params` record rate indices, and TX DAPM `PRE_PMU` calls `tegra210_sfc_init()` to program RAM.
- Risks: DAI capabilities advertise `S8`, but CIF programming rejects it; mono/stereo conversion controls only update software fields and take effect on the next CIF programming event; unsupported conversions depend on the sentinel matrix being correct, so table/index mismatches fail at runtime rather than compile time.
- Study notes: `TEGRA210_SFC_RX_FREQ`/`TX_FREQ` receive the rate-table index, not raw Hz; most of the file is coefficient data, so the control flow around `rate_to_idx`, `startup`, `hw_params`, and `PRE_PMU` is the key logic to read.

## `sources/bpf-next/sound/soc/tegra/tegra210_sfc.h`
- Purpose: SFC register definitions, rate/RAM constants, path enum, and minimal per-device state.
- Important symbols: `TEGRA210_SFC_NUM_RATES`, `TEGRA210_SFC_COEF_RAM_DEPTH`, and the RAM control bits define the coefficient-loader ABI; `enum tegra210_sfc_path` indexes per-path mono/stereo conversion settings in `struct tegra210_sfc`.
- Dependencies/integration: shared by the SFC driver; the state struct is intentionally small because conversion specifics live in the large static coefficient tables in the `.c` file.
- Risks: because `srate_in`/`srate_out` are stored as indices, any caller treating them as Hz would be wrong.
- Study notes: RX/TX CIF and RX/TX frequency registers are separate, which matches the split RX/TX DAI `hw_params` callbacks in the implementation.

## `sources/bpf-next/sound/soc/tegra/tegra30_ahub.c`
- Purpose: core Tegra30/114/124 AHUB driver providing global APBIF/AHUB regmaps, runtime PM, child-device population, CIF formatter helpers, exported FIFO allocation/routing APIs, and SoC-specific reset/CIF differences.
- Important symbols: exported helpers `tegra30_ahub_allocate_*_fifo()`, `enable/disable/free_*_fifo()`, and `set/unset_rx_cif_source()` form the public control API for child audio blocks; `tegra30_ahub_runtime_resume()` asserts resets, enables clocks, deasserts resets, and syncs both regmaps; `tegra30_ahub_set_cif()`/`tegra124_ahub_set_cif()` pack generic CIF config structs into hardware-specific bit layouts.
- Dependencies/integration: uses a global singleton `static struct tegra30_ahub *ahub`; probe creates APBIF and AHUB regmaps from two MMIO resources, selects SoC data from DT match, and `of_platform_populate()` spawns child devices.
- Risks: the singleton design assumes a single AHUB instance system-wide; exported helpers ignore `pm_runtime_get_sync()` error returns; allocator/setup paths hardcode a narrow default configuration (16-bit stereo, 4 APBIF channels) and the file comments admit many hardware features are still unsupported.
- Study notes: APBIF and AHUB are separate register spaces with separate regmaps; this driver is infrastructure, not a user-facing audio module, so the exported APIs and CIF packers are the main artifacts to trace.

## `sources/bpf-next/sound/soc/tegra/tegra30_ahub.h`
- Purpose: exhaustive AHUB/APBIF register map, CIF bitfields, routing enums, exported API declarations, and the main SoC/driver state structs.
- Important symbols: `struct tegra30_ahub_cif_conf` is the generic CIF description consumed by both `tegra30_ahub_set_cif()` and `tegra124_ahub_set_cif()`; `enum tegra30_ahub_txcif`/`rxcif` define the routing namespace written into `AUDIO_RX` registers; `struct tegra30_ahub_soc_data` abstracts SoC-specific CIF packing and reset count.
- Dependencies/integration: included by the AHUB driver and by children that need FIFO/routing APIs or CIF definitions.
- Risks: visible enum naming inconsistencies such as `TEGRA30_AHUB_RXcIF_APBIF_RX2` and unusual DAM receiver entries make this header worth verifying against hardware docs before extending it; comments explicitly note that newer SoCs have more hardware capability than this ABI models.
- Study notes: this header is the reference point for understanding older Tegra audio topology because it defines both the routing space and the packed CIF control format.
