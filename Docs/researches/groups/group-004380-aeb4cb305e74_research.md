## `sources/bpf-next/sound/soc/renesas/rcar/adg.c`
- Purpose: ADG clock/orchestration layer for R-Car sound; owns input clocks, derived BRGA/BRGB rates, exported clockouts, and timing-selection programming used by SSI/SRC/CMD paths.
- Important symbols/config: `struct rsnd_adg`; `rsnd_adg_calculate_brgx()` encodes divider fields; `rsnd_adg_get_timesel_ratio()` / `__rsnd_adg_get_timesel_ratio()` choose best source/divider for rate conversion; `rsnd_adg_ssi_clk_try_start()` switches `BRGCKR`/`AUDIO_CLK_SEL`; DT-facing clock names differ by generation (`clkin_name_gen2/gen4`, `clkout_name_gen2`), `clock-frequency` and `#clock-cells` drive clkout registration.
- Dependencies/integration/risks: depends on Linux clk framework, OF clock provider APIs, and register helpers from `gen.c`; called from `ssi.c`, `src.c`, `cmd.c`, and `core.c` probe/suspend paths. Risk areas: approximate `CLKI` fallback, SSI8/SSI9 special cases, a suspicious write in `rsnd_adg_ssi_clk_try_start()` using `adg->ckr` instead of newly computed `ckr`, and heavy reliance on DT clock topology being sane.

## `sources/bpf-next/sound/soc/renesas/rcar/cmd.c`
- Purpose: CMD module wrapper for SCU routing between SRC/CTU/MIX/DVC and downstream busif/clock selection; mainly a route-programming and start/stop shim.
- Important symbols/config: `rsnd_cmd_init()` computes `CMD_ROUTE_SLCT` from source IDs, mixer fan-in, and `cmd_case[]`; also programs `CMD_BUSIF_MODE`, `CMD_BUSIF_DALIGN`, and ADG timing via `rsnd_adg_set_cmd_timsel_gen2()`. `rsnd_cmd_probe()` sizes CMD count from `priv->dvc_nr`, effectively coupling CMD presence to DVC instances.
- Dependencies/integration/risks: depends on DVC/MIX/SRC graph discovered in `core.c`, and on ADG timing setup. Risk is largely topology correctness: comments explicitly say impossible routing is not validated, so DT/integrator mistakes can produce bad hardware routes without early rejection.

## `sources/bpf-next/sound/soc/renesas/rcar/core.c`
- Purpose: driver spine for R-Car sound; defines module lifecycle sequencing, DAI parsing/registration, PCM ops, hw rules, kcontrol helpers, probe/remove/suspend, and the common “pipeline of modules” abstraction.
- Important symbols/config: `rsnd_mod_ops` call sequencing is driven by `rsnd_dai_call(...)` and per-op status bitfields in `rsnd.h`; `rsnd_mod_sequence` defines playback/capture order; channel/rate helpers (`rsnd_runtime_channel_*`, `rsnd_get_dalign`, `rsnd_get_busif_shift`) encode format and routing semantics; `rsnd_dai_probe()` parses both simple-card and audio-graph DT layouts; `rsnd_hw_params()` also handles DPCM FE/BE conversion bookkeeping and SRC ratio constraints.
- Dependencies/integration/risks: integrates every module probe/remove function, registers ASoC DAIs/components, and drives ADG suspend/resume. Study points: status machine prevents duplicate init/start/stop in shared-module topologies; TDM split/extend logic is distributed here and in SSI/SSIU; risks include complex FE/BE conversion rules, silent assumptions about DT numbering, and fallback behavior (`-EAGAIN` -> PIO) that changes runtime architecture.

## `sources/bpf-next/sound/soc/renesas/rcar/ctu.c`
- Purpose: Channel Count/Conversion Unit control; exposes mixer-style controls for pass-through or matrix coefficients and attaches CTU blocks into CMD-routed pipelines.
- Important symbols/config: `struct rsnd_ctu` stores pass map, four coefficient rows (`sv[4]`), and reset control; `rsnd_ctu_value_init()` programs `CTU_CPMDR`, `CTU_SCMDR`, `CTU_SVxxR`; `rsnd_ctu_id()`/`id_sub()` collapse raw IDs into shared hardware block + subchannel numbering; PCM-new registers `CTU Pass`, `CTU SV0..SV3`, `CTU Reset`.
- Dependencies/integration/risks: probe attaches CTU to CMD via `rsnd_cmd_attach()`, uses core kcontrol infrastructure, and relies on SCU regmap from `gen.c`. Risks: matrix programming is entirely user-driven, reset only clears software shadow state, and comments warn CTU should not be combined with TDM split semantics.

## `sources/bpf-next/sound/soc/renesas/rcar/debugfs.c`
- Purpose: debugfs inspection surface for non-Gen1 devices; dumps ADG clock info plus per-module status/register windows for each playback/capture stream.
- Important symbols/config: `rsnd_debugfs_show()` walks active module chain via `for_each_rsnd_mod`, prints `status`, and delegates to each module’s optional `debug_info`; `rsnd_debugfs_reg_show()` is the raw register dumper used by module-specific debug callbacks.
- Dependencies/integration/risks: depends on `debug_info` hooks implemented in `src/ssi/ssiu/mix/dvc/ctu/cmd/dma` and on physical/base address helpers from `gen.c`. Main limitation is observability only for connected modules; ADG is special-cased because it is not in `io->mod[]`.

## `sources/bpf-next/sound/soc/renesas/rcar/dma.c`
- Purpose: unified DMA layer covering standard DMAEngine channels (`audmac`) and Audio-DMAC peri-peri (`audmac-pp`), including path discovery, address derivation, attach/start/stop, and pointer reporting.
- Important symbols/config: `struct rsnd_dma` models a transfer edge between `mod_from` and `mod_to`; `rsnd_dma_of_path()` infers whether a stream segment uses normal DMA or peri-peri based on pipeline position; `rsnd_gen2_dma_addr()` / `rsnd_gen4_dma_addr()` hardcode register-address mappings; `rsnd_dma_alloc()` chooses `rsnd_dmaen_ops` vs `rsnd_dmapp_ops`.
- Dependencies/integration/risks: uses OF DMA channels requested by source/SSI/SSIU/DVC modules and address info from `gen.c`; `core.c` and module probes call `rsnd_dma_attach()`. Risk areas: many generation-/busif-specific magic tables, incomplete support (`SSI9-4..7` warned unsupported, Gen4 limited to SSI0), and fallback to PIO when DMA attach fails.

## `sources/bpf-next/sound/soc/renesas/rcar/dvc.c`
- Purpose: Digital Volume Control block for per-channel volume, mute, and ramping on playback/capture streams; sits behind CMD in the SCU chain.
- Important symbols/config: `struct rsnd_dvc` keeps kcontrol state for volume/mute/ramp; `rsnd_dvc_volume_init()` programs `DVC_ADINR`, `DVUCR`, ramp registers, and initial per-channel volume; `rsnd_dvc_volume_update()` applies live kcontrol changes through `DVC_DVUER`; PCM controls are named directionally (`DVC Out/In ...`).
- Dependencies/integration/risks: depends on core kcontrol helpers, CMD attachment, DMA channel lookup via `rsnd_dvc_dma_req()`, and DALIGN/channel helpers from `core.c`. Risk: ramp mode uses a scaled-down approximation (`VRDBR` derived from 24-bit volume), so user-visible ramp behavior is tightly hardware-specific and not obviously linear.

## `sources/bpf-next/sound/soc/renesas/rcar/gen.c`
- Purpose: generation abstraction for register access; maps resource names (`ssi`, `ssiu`, `scu`, `adg`, `sdmc`) into regmaps and pseudo-register IDs shared by the rest of the driver.
- Important symbols/config: `struct rsnd_gen` stores per-base MMIO/regmap plus per-pseudo-register `regmap_field`; `rsnd_mod_read/write/bset()` are the central register accessors; `conf_common_*` tables define the ABI between pseudo-register enums in `rsnd.h` and real offsets/id strides; `rsnd_gen1_probe/gen2_probe/gen4_probe` choose mappings by SoC generation.
- Dependencies/integration/risks: every module depends on this file for register IO; debugfs also uses its physical/base-address helpers. Study note: this file is the best map for translating pseudo-register names to actual hardware windows. Risk is silent breakage when offset tables diverge from new silicon revisions; unsupported register accesses only log at runtime.

## `sources/bpf-next/sound/soc/renesas/rcar/mix.c`
- Purpose: SCU mixer block managing up to four SRC-fed inputs into one output with per-input attenuation and optional ramping.
- Important symbols/config: `struct rsnd_mix` tracks one scalar control per physical input lane (`volumeA..D`) plus global ramp controls; `rsnd_mix_pcm_new()` maps SRC IDs to mixer slots (`MDBAR/B/C/D`) and sets one-time shared controls; `rsnd_mix_volume_init/update()` program `MIX_ADINR`, `MIX_MIXMR`, `MIX_MVPDR`, `MIX_MDB*`.
- Dependencies/integration/risks: attaches through CMD, depends on source-ID conventions from hardware topology, and uses shared `volume_ramp_rate[]` from `core.c`. Risk: source-to-volume-slot mapping is hardcoded and partial; an unexpected SRC ID is fatal, so topology assumptions matter.

## `sources/bpf-next/sound/soc/renesas/rcar/msiof.c`
- Purpose: separate Gen4 MSIOF-as-I2S ASoC driver, not part of `rsnd`; provides a simpler DMAengine-backed stereo interface using MSIOF in clock-consumer mode only.
- Important symbols/config: top-of-file notes are critical design constraints: no provider mode, no 24-bit format, use reset controller instead of TXRST/RXRST, configure both TX/RX registers together, expect unavoidable FSERR noise. `msiof_hw_start/stop()` sequence reset, DMA trigger, register programming, interrupt enable, and engine enable; DAI only exposes `I2S`/`LEFT_J`, `NB_NF`, stereo, 16/32-bit formats.
- Dependencies/integration/risks: depends on `sh_msiof.h` register definitions, dmaengine PCM, OF graph presence as “sound mode” detection, IRQ handling, and runtime PM. Main risks are explicitly documented hardware quirks: R/L inversion on capture, residual FSERRs, format limitations, and complexity from shared TX/RX register programming.

## `sources/bpf-next/sound/soc/renesas/rcar/rsnd.h`
- Purpose: internal ABI for the R-Car sound driver family; declares pseudo-register enum, module types/ops, per-stream/per-DAI/per-driver state, helper macros, and cross-file APIs.
- Important symbols/config: `enum rsnd_reg` and its index macros are the register contract with `gen.c`; `struct rsnd_mod_ops` defines lifecycle/data-path hooks; `struct rsnd_dai_stream`, `struct rsnd_dai`, and `struct rsnd_priv` are the central graph/runtime objects; status-shift/add/call macros encode the lifecycle state machine used by `core.c`.
- Dependencies/integration/risks: every other `rsnd` file includes this header. Study note: understanding `RSND_MOD_*` ordering, `io->mod[]`, `component_dais[]`, and generation flags is prerequisite to reading the implementation. Risk is macro density: behavior like lifecycle ordering, channel normalization, or DT parsing is often hidden behind compact helpers.

## `sources/bpf-next/sound/soc/renesas/rcar/src.c`
- Purpose: Sampling Rate Converter block with async conversion, synchronous runtime-retunable conversion, DMA hookup, IRQ/XRUN handling, and SRC-specific ALSA controls.
- Important symbols/config: `rsnd_src_get_rate()` mediates “in” vs “out” rates depending on playback/capture direction; `rsnd_src_init_convert_rate()` programs route/busif/BSDSR/BSISR/timing tables and calls ADG timesel setup; `rsnd_src_set_convert_rate()` supports live synchronous-rate stepping within 1% increments; PCM controls expose `SRC Out/In Rate Switch` and `SRC Out/In Rate`.
- Dependencies/integration/risks: depends on ADG timing, DMA attach, SCU IRQs, channel helpers, and FE/BE conversion data set in `core.c`. Risks: many hardware-specific tables by SRC ID/channel/ratio, partial per-unit limits, workaround paths that mask overflow in sync mode, and DT probe requiring valid IRQ even though comments say non-DT IRQ is unsupported.

## `sources/bpf-next/sound/soc/renesas/rcar/ssi.c`
- Purpose: SSI endpoint implementation covering DMA and PIO modes, master-clock generation through ADG, pin-sharing, multi-SSI/TDM behavior, interrupt/XRUN handling, and fallback from DMA to PIO.
- Important symbols/config: `struct rsnd_ssi` caches `SSICR`/`SSIWSR` fields and PIO pointer state; `rsnd_ssi_clk_query()` finds usable master-clock multiples; `rsnd_ssi_master_clk_start()` programs ADG-backed clocking for provider mode; `rsnd_ssi_config_init()` translates DAI format/TDM/width into register bits; `rsnd_ssi_dma_ops` vs `rsnd_ssi_pio_ops` split transfer model.
- Dependencies/integration/risks: tightly coupled to ADG, SSIU, DMA, and core channel/rate helpers; DT flags `shared-pin`, `no-busif`, `pio-transfer` materially change behavior. Risk surface is large: shared parent SSI state, multi-secondary synchronization, TDM split special width handling, and fallback paths mean lifecycle bugs can be topology-dependent.

## `sources/bpf-next/sound/soc/renesas/rcar/ssiu.c`
- Purpose: SSIU/busif companion for SSI, handling busif enablement, TDM mode programming, pin-sharing/multi-SSI synchronization bits, HDMI selection, and BUSIF error status/interrupt control.
- Important symbols/config: `struct rsnd_ssiu` stores per-busif status plus derived `id`/`id_sub`; generation-specific `gen2_id/gen3_id/gen4_id` tables map linear probe order to SSI/busif coordinates; `rsnd_ssiu_init_gen2()` sets `SSI_MODE*`, per-busif `ADINR/MODE/DALIGN`, and HDMI routing; `rsnd_ssiu_busif_err_status_clear()` is consumed by SSI interrupt handling.
- Dependencies/integration/risks: depends on SSI topology from `ssi.c`, core TDM flags, register mapping from `gen.c`, and DMA channels for busif-backed transfers. Risks: ID derivation is table-driven and fragile, compatibility mode silently invents BUSIF0 connections when no `rcar_sound,ssiu` DT node exists, and several paths special-case SSI0/SSI9/Gen4.
