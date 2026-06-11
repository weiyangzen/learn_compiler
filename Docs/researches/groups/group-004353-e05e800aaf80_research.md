## `sources/bpf-next/sound/soc/fsl/fsl_easrc.c`
- Purpose: main ASoC driver for NXP eASRC hardware. It exposes a PCM DAI, ALSA controls for dither/IEC958 metadata, and a mem2mem conversion backend through shared `fsl_asrc` hooks.
- Important symbols/config: `FSL_EASRC_FORMATS`; IEC958 control handlers (`fsl_easrc_iec958_*`, `fsl_easrc_get/set_reg`); resampler/prefilter programming (`fsl_easrc_set_rs_ratio`, `fsl_easrc_resampler_config`, `fsl_easrc_prefilter_config`); context/slot allocation (`fsl_easrc_request_context`, `fsl_easrc_config_slot`, `fsl_easrc_release_slot`); runtime PM reload path (`fsl_easrc_runtime_resume`) that restores firmware-derived coefficient RAM.
- Dependencies/integration: heavily regmap-driven; depends on firmware blob layout from `fsl_easrc.h`; plugs into ALSA SoC as both `fsl-easrc-dai` and shared `fsl_asrc_component`; uses runtime PM, DMA slave channels named like `ctx0_rx`, and OF properties `fsl,asrc-rate`, `fsl,asrc-format`, `firmware-name`.
- Risks/study notes: firmware parsing trusts in-memory blob structure with no visible size/sanity validation beyond presence; several coefficient paths reinterpret `u64` as `u32 *`, so endianness/layout assumptions matter; `hw_params()` requests a context before later configuration steps and visible failure paths do not explicitly unwind it; stop logic polls/flushes FIFOs in a retry loop, so hang timing is hardware-sensitive.

## `sources/bpf-next/sound/soc/fsl/fsl_easrc.h`
- Purpose: register map, bitfield encoders, firmware blob ABI, and private runtime structures for the eASRC driver.
- Important symbols/config: `REG_EASRC_*` address macros; `EASRC_CC/CCE1/CCE2/...` field encoders; firmware ABI structs `asrc_firmware_hdr`, `interp_params`, `prefil_params`; runtime structs `fsl_easrc_data_fmt`, `fsl_easrc_io_params`, `fsl_easrc_ctx_priv`, `fsl_easrc_priv`.
- Dependencies/integration: included by `fsl_easrc.c`; also depends on `fsl_asrc_common.h` types and ALSA format enums. The packed firmware structs are directly cast onto firmware bytes, so this header effectively defines the on-disk coefficient format.
- Risks/study notes: the ABI is layout-sensitive because of `__packed__` and direct casting; constants like `PREFILTER_MEM_LEN`, tap counts, and width enums are central to the memory-allocation math in the C file; `EASRC_IRQC_OERM(v)` references `EASRC_IEQC_OERM_MASK`, which looks like a typo/bug in the macro set.

## `sources/bpf-next/sound/soc/fsl/fsl_esai.c`
- Purpose: CPU DAI driver for Freescale/NXP ESAI, covering clock generation, TDM slotting, DMA hookup, trigger sequencing, and xrun recovery.
- Important symbols/config: `fsl_esai_divisor_cal()` computes PSR/PM/FP divider settings; `fsl_esai_set_dai_sysclk()` and `fsl_esai_set_bclk()` derive HCK/SCK; `fsl_esai_set_dai_fmt()` maps ASoC DAI format flags onto ESAI polarity/frame bits; `fsl_esai_hw_reset()` is deferred work that fully resets and restores the block after xruns on selected SoCs.
- Dependencies/integration: uses regmap, multiple clocks (`core`, `extal`, `fsys`, optional `spba`), runtime PM, shared IRQ, and `imx_pcm_dma_init()` for DMAengine PCM. OF match data selects SoC behavior via `reset_at_xrun`.
- Risks/study notes: the static global `fsl_esai_dai` is mutated in probe for synchronous mode, so multiple instances could share modified capability flags; divider code allows approximate ratios within a 0.1% window rather than requiring exact matches; reset work intentionally ignores some restore/init failures and relies on regcache to rebuild state.

## `sources/bpf-next/sound/soc/fsl/fsl_esai.h`
- Purpose: ESAI register definitions and bitfield macros used by the DAI driver.
- Important symbols/config: `REG_ESAI_*` register map, `REG_ESAI_x*()` direction helpers, clock source IDs (`ESAI_HCKT_FSYS`, etc.), divider encoders (`ESAI_xCCR_xPSR/xPM/xFP`), slot mask encoders, FIFO enable/reset macros, and sample-width packing macro `ESAI_xCR_xSWS(s, w)`.
- Dependencies/integration: consumed by `fsl_esai.c` to translate ALSA format/clock/TDM settings into register writes. The macro layer encodes many hardware-specific off-by-one transformations.
- Risks/study notes: several macros are non-obvious encodings rather than plain shifts, especially `xSWS`, `xFCR_TE/RE`, and divider setters; this header is effectively the hardware programming model, so auditing callsites usually requires checking the encoded semantics here first.

## `sources/bpf-next/sound/soc/fsl/fsl_micfil.c`
- Purpose: ASoC capture driver for NXP MICFIL PDM microphone hardware, including decimation-quality control, DMA setup, runtime clocking, and optional hardware voice activity detection.
- Important symbols/config: per-SoC capability tables `fsl_micfil_*`; user controls for quality/range/DC remover/HWVAD; `fsl_micfil_hw_params()` computes root clock, divider, CIC OSR, DSD bypass, and DMA burst behavior; HWVAD configuration is split between energy/envelope mode helpers and IRQ handlers.
- Dependencies/integration: relies on regmap, runtime PM, PLL helper functions from `fsl_utils.h`, DMAengine PCM registration, and four IRQ lines (data, error, HWVAD event, HWVAD error). DT drives compatible-specific features, dataline mask, and clock availability.
- Risks/study notes: probe mutates the global static `fsl_micfil_dai.capture.formats`, so instance-specific format differences can leak across devices; many controls cache state in `struct fsl_micfil` and only partially mirror hardware state; `imx943` uses an alternate regmap/default table with `fifo_offset = -4`, which is easy to miss when tracing FIFO addresses.

## `sources/bpf-next/sound/soc/fsl/fsl_micfil.h`
- Purpose: MICFIL register map, control/status bitfields, HWVAD/DC-remover constants, and small capability structs.
- Important symbols/config: `REG_MICFIL_*` register definitions; `MICFIL_CTRL1/CTRL2`, FIFO/DC/HWVAD field macros; quality selector encodings; output gain/channel shift helpers; `fsl_micfil_verid` and `fsl_micfil_param` expose optional hardware feature discovery.
- Dependencies/integration: included by `fsl_micfil.c`; version/parameter fields are only meaningful on SoCs flagged with `use_verid`. The header also defines the channel/IRQ counts used throughout the driver.
- Risks/study notes: several fields are write-1-to-clear and that behavior is only implied by comments/macros, not type safety; the header mixes pure register layout with policy constants like `MICFIL_DMA_MAXBURST_RX`, so it serves as both ABI and driver-tuning surface.

## `sources/bpf-next/sound/soc/fsl/fsl_mqs.c`
- Purpose: minimal ASoC playback driver for MQS output, with SoC-specific control-register backends in dedicated MMIO space, GPR/syscon, or SCMI system-manager space.
- Important symbols/config: `fsl_mqs_soc_data` abstracts register location/bit layout; `fsl_mqs_sm_read/write()` adapt SCMI-controlled settings into regmap; `fsl_mqs_hw_params()` derives divider/oversample settings from `mclk`; startup/shutdown only toggle the enable bit.
- Dependencies/integration: integrates as a simple component/DAI, depends on `mclk` and sometimes `core` clock, and may use syscon or SCMI instead of direct MMIO. OF match data selects the control path and bit layout.
- Risks/study notes: if divider calculation fails, the driver logs an error but still returns success from `hw_params()`, so misconfigured playback can proceed; runtime PM callbacks unconditionally toggle `ipg` even though it is only acquired for `TYPE_REG_OWN`, which is a visible hazard for GPR/SM-backed variants; no explicit sample-format flexibility beyond stereo `S16_LE`.

## `sources/bpf-next/sound/soc/fsl/fsl_qmc_audio.c`
- Purpose: ASoC PCM/component layer on top of QUICC/QE QMC transparent channels, with one DAI per DT child and DMA buffer handling driven by QMC channel callbacks.
- Important symbols/config: `qmc_dai` models one logical audio interface backed by one or more QMC channels; `qmc_dai_prtd` tracks per-substream DMA windowing; PCM callbacks submit read/write descriptors with `qmc_chan_*_submit`; constraint helpers derive valid channel counts and sample formats from available 8-bit timeslots.
- Dependencies/integration: depends on the QE/QMC API (`qmc_chan_get_info`, `qmc_chan_start/stop/reset`, submit callbacks), managed DMA buffer allocation, and DT children containing `reg` and `fsl,qmc-chan` phandles. It registers a multi-DAI ASoC component rather than a separate PCM DMA engine.
- Risks/study notes: completion callbacks immediately resubmit the next period, so correctness depends on `qmc_chan_stop/reset` preventing late callbacks after STOP/PAUSE; supported formats intentionally exclude little-endian sample formats; `qmc_dai_get_data()` uses `index > num_dais` rather than `>=`, which is a visible bounds-check smell even if normal call flow keeps indices valid.

## `sources/bpf-next/sound/soc/fsl/fsl_rpmsg.c`
- Purpose: lightweight CPU DAI wrapper for rpmsg-based remote audio backends, mainly exposing rates/formats, optional large DMA buffers, and per-stream `mclk`/PLL parent handling.
- Important symbols/config: `fsl_rpmsg_hw_params()` walks the `mclk` parent chain to find `pll8k`/`pll11k` and switches parent based on whether the rate is an 8 kHz multiple; probe clones the template DAI, applies SoC-specific capabilities, optionally special-cases `"rpmsg-micfil-channel"`, and enables low-power-audio buffer sizing through `fsl,enable-lpa`.
- Dependencies/integration: uses runtime PM for `ipg`/`dma` clocks, optional `mclk` and PLL parents, and registers only the DAI/component side. DT properties provide compatible-specific limits and the rpmsg channel name that becomes the CPU DAI name.
- Risks/study notes: large-buffer mode reserves very large static DMA buffers; the file-level `FSL_RPMSG_RATES`/`FSL_RPMSG_FORMATS` macros are effectively stale relative to per-SoC capability tables; this driver does not itself manage rpmsg messaging, so it is mostly the ASoC-facing clock/capability shim.

## `sources/bpf-next/sound/soc/fsl/fsl_rpmsg.h`
- Purpose: private data definitions for the rpmsg audio DAI wrapper.
- Important symbols/config: `fsl_rpmsg_soc_data` carries per-compatible ALSA rate/format masks; `struct fsl_rpmsg` stores optional clocks, active `mclk` stream bitmap, optional child sound-card platform device pointer, low-power-audio flags, and preallocated buffer sizes.
- Dependencies/integration: included by `fsl_rpmsg.c`; ties together clock-management state with SoC capability selection.
- Risks/study notes: the header is small but semantically important because `mclk_streams` gates per-stream clock lifetimes and `buffer_size[]` drives memory footprint decisions made at probe time.
