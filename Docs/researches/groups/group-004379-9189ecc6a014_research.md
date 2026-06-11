## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.h`
- Purpose: small interface header for building Qualcomm QDSP6 LPASS backend DAI tables and DT DAI-name translation.
- Key symbols: `struct q6dsp_audio_port_dai_driver_config` packages optional `probe`/`remove` hooks plus per-bus `snd_soc_dai_ops` pointers for HDMI, SLIMbus, I2S, TDM, DMA, USB.
- Exports: `q6dsp_audio_ports_set_config()` returns a generated `snd_soc_dai_driver` array and count; `q6dsp_audio_ports_of_xlate_dai_name()` maps OF phandle args to DAI names.
- Dependencies: ALSA SoC core types (`snd_soc_dai`, `snd_soc_dai_ops`, `snd_soc_component`), OF phandle parsing, device model.
- Study notes / risks: this is only a contract layer; lifetime/ownership of returned DAI arrays and exact mapping policy live elsewhere.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6prm-clocks.c`
- Purpose: registers LPASS clock resources exposed through the Q6 PRM service as a Linux platform clock driver.
- Key symbols: `Q6PRM_CLK()` fills `struct q6dsp_clk_init`; `q6prm_clks[]` enumerates many LPASS MI2S/MCLK IDs plus `Q6DSP_VOTE_CLK(...)` entries for hardware-core votes; `q6dsp_clk_q6prm` binds the list to PRM callbacks.
- Integration: OF match `"qcom,q6prm-lpass-clocks"` passes `q6dsp_clk_q6prm` via `.data`; probe is delegated to shared `q6dsp_clock_dev_probe`.
- Dependencies: dt-bindings for LPASS port IDs, shared `q6dsp-lpass-clocks.h`, PRM control functions from `q6prm.c`.
- Risks / notes: all fixed-rate entries default to `19200000`; correctness depends on downstream users overriding/setting rates through PRM rather than assuming that constant is physically programmed.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6prm.c`
- Purpose: implements the Q6 Proxy Resource Manager transport over GPR/APM for hardware-core votes and LPASS clock request/release.
- Key symbols: `struct q6prm` stores `gpr_device_t`, waitqueue, response buffer, mutex; request packet structs wrap `apm_module_param_data`; exported APIs are `q6prm_vote_lpass_core_hw()`, `q6prm_unvote_lpass_core_hw()`, `q6prm_set_lpass_clock()`.
- Command flow: `q6prm_set_hw_core_req()`, `q6prm_request_lpass_clock()`, and `q6prm_release_lpass_clock()` allocate APR/GPR packets with `audioreach_alloc_cmd_pkt()`, fill `PARAM_ID_RSC_*`, then synchronously wait via `audioreach_send_cmd_sync()`.
- Integration: GPR driver match is `"qcom,q6prm"`; `prm_probe()` defers until `q6apm_is_adsp_ready()` then populates child OF devices, which is how the separate clock driver appears under PRM.
- Risks / study notes: `client_name`/`client_handle` are ignored in vote APIs, so this implementation behaves like a simple on/off vote wrapper; release path ignores most clock parameters except ID; response handling only watches two opcodes.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6prm.h`
- Purpose: public PRM header defining firmware-visible clock/core IDs and exported control APIs.
- Important configuration: many `Q6PRM_LPASS_CLK_ID_*` numeric constants, clock-source defaults (`Q6PRM_LPASS_CLK_SRC_INTERNAL`, `Q6PRM_LPASS_CLK_ROOT_DEFAULT`), and hardware-core IDs (`LPASS`, `DCODEC`).
- Exports: prototypes for `q6prm_set_lpass_clock()`, `q6prm_vote_lpass_core_hw()`, `q6prm_unvote_lpass_core_hw()`.
- Integration role: shared between PRM backend and clock-registration code; numeric IDs are ABI with DSP firmware.
- Risks / notes: several comments/labels are typo-prone (`Quartnery`, `NPL MCLK for WSA2 core` vs 2X naming); the numeric values matter more than comment text.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6routing.c`
- Purpose: ASoC routing component that exposes mixer controls and DAPM routes between Qualcomm frontend multimedia sessions and many backend AFE/ADM ports.
- Key symbols: `struct session_data` tracks per-session/port routing state and open COPPs; global singleton `routing_data`; exported stream APIs `q6routing_stream_open()` and `q6routing_stream_close()`.
- Integration: large `Q6ROUTING_*` macros generate hundreds of `SOC_SINGLE_EXT` controls and DAPM routes; `routing_hw_params()` caches BE format/rate/channel info used later when `q6routing_stream_open()` calls `q6adm_open()` and `q6adm_matrix_map()`.
- Dependencies: Q6 ADM/AFE/ASM headers, ALSA SoC DAPM/control infrastructure, backend port IDs from dt-bindings.
- Risks / study notes: singleton global state means one device instance model; `stream_type` parameters are currently unused; mixer put/get paths change `session->port_id` without explicit locking; unsupported PCM formats leave `bits_per_sample` unchanged.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6routing.h`
- Purpose: narrow public header for the routing component’s stream lifecycle hooks.
- Exports: `q6routing_stream_open()` and `q6routing_stream_close()`.
- Integration role: lets frontend/ASM code ask the routing component to materialize or tear down ADM COPP routing.
- Dependencies: no type exposure beyond integers, keeping callers decoupled from routing internals.
- Risks / notes: interface is minimal and hides routing state; `stream_type` is part of ABI even though visible implementation does not use it.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6usb.c`
- Purpose: Qualcomm USB backend DAI for DSP USB audio offload, plus glue to the `snd_soc_usb` framework and a QC auxiliary device.
- Key symbols: `struct q6usb_port_data` holds `snd_soc_usb`, jack pointer, DSP offload private data, and a list of discovered USB devices; `q6usb_hw_params()` validates the active USB device format then sends device parameters to AFE with `afe_port_send_usb_dev_param()`.
- Integration: registers one BE DAI `USB_RX_BE` with id `USB_RX`; component match is `"qcom,q6usb"`; component probe creates aux device `"qc-usb-audio-offload"` and a `snd_soc_usb` port with callbacks for connection status and route updates.
- Dependencies: AFE USB config, ASoC USB helpers, DAPM traversal to find active `MultiMedia* -> USB Mixer` route, IOMMU SID parsing from DT property `iommus`, interrupt index property `qcom,usb-audio-intr-idx`.
- Risks / study notes: only playback offload is handled; latest-connected USB device wins via `list_last_entry`; `snd_soc_usb_allocate_port()` failure is collapsed to `-ENOMEM` even for other PTR_ERR causes; route detection depends on widget naming conventions.

## `sources/bpf-next/sound/soc/qcom/qdsp6/topology.c`
- Purpose: parses Qualcomm AudioReach topology firmware into runtime graph/subgraph/container/module objects and wires ASoC topology controls/widgets to DSP graph metadata.
- Key symbols: allocators for `audioreach_graph_info`, `audioreach_sub_graph`, `audioreach_container`, `audioreach_module`; token scanners `audioreach_get_*_array()` and `audioreach_parse_*_tokens()`; exported initializer `audioreach_tplg_init()`.
- Integration: `audioreach_tplg_ops` plugs into `snd_soc_tplg_component_load()`, handling control/widget/route/link callbacks; mixers use `struct snd_ar_control` to connect FE/BE subgraphs; PGA widgets bind `audioreach_pga_event()` to push gain post-power-up.
- Dependencies: firmware file path is `qcom/<card->driver_name>/<card->name>-tplg.bin`; relies heavily on `snd_ar_tokens.h`, `idr`, AudioReach/Q6 APM types, and DAPM widget/control private storage.
- Risks / study notes: several parsers assume vendor arrays exist and do not null-check before dereference; unsupported widget/module types often return `-EINVAL`; graph connectivity is stored by mutating shared `graph_info`, so duplicate/incorrect topology tokens can break routing globally.

## `sources/bpf-next/sound/soc/qcom/sc7180.c`
- Purpose: machine driver for SC7180 boards, covering both direct LPASS and QDSP6-backed variants plus special cases like dual-DMIC and CoachZ.
- Key symbols: `struct sc7180_snd_data` tracks card, MCLK refcount, jacks, optional DMIC GPIO mux; init paths split between `sc7180_init()` and `sc7180_qdsp_init()`.
- Integration: `sc7180_snd_platform_probe()` selects widget/control sets from DT compatible and `dmic-gpios`, calls `qcom_snd_parse_of()`, then patches pre-created DAI links with ops/init/fixup based on `qdsp` and `no_headphone` modes.
- Dependencies: Realtek RT5682/RT5682S codec control, Q6AFE clock IDs, GPIO consumer API, DP/MI2S DAI IDs from dt-bindings.
- Risks / study notes: many `snd_soc_dai_set_*` calls ignore return values; primary MI2S clocking is refcounted but not guarded by locking; BE fixup hard-forces 48 kHz stereo on QDSP backends.

## `sources/bpf-next/sound/soc/qcom/sc7280.c`
- Purpose: SC7280 machine driver combining MI2S, SoundWire codec DMA links, HDMI, and RT5682S headset support.
- Key symbols: `struct sc7280_snd_data` adds `jack_setup` and `stream_prepared[LPASS_MAX_PORTS]`; `sc7280_headset_init()` shares one headset jack across several DAI IDs; `sc7280_snd_swr_prepare()` and companions delegate SoundWire lifecycle.
- Integration: all links get `sc7280_init` and `sc7280_ops`; backend links (`no_pcm`) also get `sc7280_snd_be_hw_params_fixup()` enforcing 48 kHz, 2-channel, `S16_LE`.
- Dependencies: common Qualcomm parsing helpers, SoundWire helpers in `sdw.c`, RT5682S PLL/sysclk setup, LPASS and Q6AFE DAI/clock IDs.
- Risks / study notes: headset init loops `for_each_rtd_codec_dais()` but calls `snd_soc_component_set_jack(component, ...)` using the first component variable, which looks suspicious if multiple codec DAIs are present; `stream_prepared` is indexed by DAI ID, so array bounds rely on ID space fitting `LPASS_MAX_PORTS`.

## `sources/bpf-next/sound/soc/qcom/sc8280xp.c`
- Purpose: generic modern Qualcomm machine driver for SC8280XP-class platforms and related compatibles using SoundWire backends, DP outputs, and WCD/WSA audio paths.
- Key symbols: `struct sc8280xp_snd_data` stores `stream_prepared[AFE_PORT_MAX]`, one main jack, eight DP jacks; `sc8280xp_snd_init()` configures CPU DAI format, applies speaker safety volume caps, and sets up DP or WCD jacks.
- Integration: `sc8280xp_add_be_ops()` patches only backend links with `init`, `be_hw_params_fixup`, and `sc8280xp_be_ops`; `card->driver_name` comes from OF match `.data` strings like `"sm8550"` or `"sc8280xp"`.
- Dependencies: Qualcomm common parsing and jack helpers, Q6AFE IDs, SoundWire helper layer.
- Risks / study notes: the OF match table syntax is older-style positional initialization; correctness depends on kernel struct layout; fixup leaves format as `S16_LE` for all BEs and relaxes TX codec DMA channels only to min 1, max still 2.

## `sources/bpf-next/sound/soc/qcom/sdm845.c`
- Purpose: SDM845 machine driver covering MI2S, TDM speaker paths, SLIMbus/WCD paths, SoundWire helper integration, and RT5663 headset codec handling.
- Key symbols: `struct sdm845_snd_data` tracks multiple clock refcounts and SoundWire prepared state; `sdm845_snd_hw_params()` dispatches to RT5663 sysclk setup, TDM slot/channel programming, or SLIMbus channel-map propagation.
- Integration: `sdm845_add_ops()` assigns `sdm845_be_ops` to BE links and `sdm845_dai_init()` to all links; jack setup and SLIMbus channel maps are configured once and reused.
- Dependencies: Q6AFE clock IDs, RT5663 codec helpers, SoundWire helper layer, Qualcomm common parsing/jack helpers.
- Risks / study notes: mixed SoundWire/SLIMbus handling means startup/shutdown helpers run even for non-SDW IDs but early-return internally; many format/sysclk setter return values are ignored; TDM channel masks are hard-coded for left/right speaker topology.

## `sources/bpf-next/sound/soc/qcom/sdw.c`
- Purpose: shared Qualcomm SoundWire helper layer for machine drivers.
- Key symbols: `qcom_snd_is_sdw_dai()` defines which CPU DAI IDs need SDW handling; exported lifecycle helpers are `qcom_snd_sdw_startup()`, `qcom_snd_sdw_prepare()`, `qcom_snd_sdw_get_stream()`, `qcom_snd_sdw_shutdown()`, `qcom_snd_sdw_hw_free()`.
- Integration: startup allocates an `sdw_stream_runtime`, binds it to codec DAIs, optionally mirrors channel maps back to some overlapping DSP-bypass IDs (`RX_CODEC_DMA_RX_0`, `TX_CODEC_DMA_TX_3`); prepare enables the stream once per caller-managed flag.
- Dependencies: SoundWire core API, ALSA SoC runtime iteration, Qualcomm LPASS/Q6AFE DAI ID namespaces.
- Risks / study notes: `shutdown()` unconditionally calls `sdw_release_stream(sruntime)` without a null check; helper behavior depends on callers pairing `prepare`/`hw_free` with a persistent boolean.

## `sources/bpf-next/sound/soc/qcom/sdw.h`
- Purpose: public declarations for Qualcomm SoundWire machine-driver helpers.
- Exports: startup, shutdown, prepare, stream lookup, and hw_free helpers operating on `snd_pcm_substream`.
- Dependencies: includes `<linux/soundwire/sdw.h>` for `struct sdw_stream_runtime`.
- Integration role: consumed by multiple Qualcomm machine drivers.
- Risks / notes: callers must provide their own prepared-state storage and uphold helper sequencing.

## `sources/bpf-next/sound/soc/qcom/sm8250.c`
- Purpose: SM8250-family machine driver with SoundWire backends, MI2S codec clocking, DP jack support, and USB offload jack support.
- Key symbols: `struct sm8250_snd_data` carries standard jack plus separate `usb_offload_jack`; `sm8250_snd_init()` chooses between DP, USB offload, and WCD jack setup based on CPU DAI ID.
- Integration: only backend links get `sm8250_be_ops`, `sm8250_snd_init`, optional `sm8250_snd_exit`, and a fixed 48 kHz stereo `S16_LE` hw-param fixup; OF match `.data` sets `card->driver_name`.
- Dependencies: `usb_offload_utils`, SoundWire helpers, Qualcomm common parsing/jack helpers, Q6AFE clock IDs.
- Risks / study notes: only `USB_RX` gets explicit exit cleanup; MI2S startup configures bit clocks but there is no matching explicit shutdown for MI2S clocks beyond generic SDW shutdown, so clock disable likely depends on CPU DAI implementation.

## `sources/bpf-next/sound/soc/qcom/storm.c`
- Purpose: minimal machine driver for the IPQ806x-based Google Storm board with a single CPU<->codec link.
- Key symbols: `storm_ops_hw_params()` computes sysclk as `rate * bitwidth * 2 * STORM_SYSCLK_MULT` and programs the CPU DAI; `storm_parse_of()` resolves `cpu` and `codec` phandles.
- Integration: one statically defined DAI link named `"Primary"`; card name comes from DT property `qcom,model`; compatible is `"google,storm-audio"`.
- Dependencies: generic ASoC core only; no Qualcomm DSP helpers here.
- Risks / study notes: assumes stereo (`* 2`) and an I2S-master CPU; platform/cpu share the same OF node; no explicit format constraints beyond whatever linked DAIs provide.

## `sources/bpf-next/sound/soc/qcom/usb_offload_utils.c`
- Purpose: tiny helper module that standardizes USB offload jack setup/removal for Qualcomm machine drivers.
- Key symbols: `qcom_snd_usb_offload_jack_setup()` validates `cpu_dai->id == USB_RX` then calls `snd_soc_usb_setup_offload_jack()` once; `qcom_snd_usb_offload_jack_remove()` clears the component jack if it had been set up.
- Integration: used by machine drivers such as `sm8250.c` instead of embedding USB-offload jack logic repeatedly.
- Dependencies: ASoC USB support, `USB_RX` DAI ID from q6afe dt-bindings.
- Risks / study notes: helpers return `-EINVAL` on non-USB DAIs and `-ENODEV` in stubbed builds, so callers need to scope usage carefully.

## `sources/bpf-next/sound/soc/qcom/usb_offload_utils.h`
- Purpose: public header for optional USB offload jack helpers.
- Key configuration: functions are real only when `CONFIG_SND_SOC_QCOM_OFFLOAD_UTILS` is enabled; otherwise inline stubs return `-ENODEV`.
- Integration role: allows machine drivers to compile regardless of helper module configuration.
- Risks / notes: feature gating is explicit at call time; users should tolerate `-ENODEV` instead of treating it as fatal if USB offload is optional.

## `sources/bpf-next/sound/soc/qcom/x1e80100.c`
- Purpose: X1E80100-family machine driver with SoundWire backend management, WCD/DP jack setup, speaker safety caps, and WSA channel mapping.
- Key symbols: `x1e80100_snd_init()` caps several speaker/PA controls and sets up DP or WCD jacks; `x1e80100_snd_hw_map_channels()` translates channel counts 1-4 into PCM channel positions; `x1e80100_snd_prepare()` pushes that map into WSA CPU DAIs before common SDW prepare.
- Integration: all backend links get `init`, `be_hw_params_fixup`, and SDW-based ops; driver name comes from OF match `.data` such as `"x1e80100"` or `"glymur"`.
- Dependencies: Qualcomm common parsing, Q6AFE IDs, `q6dsp-common.h` for PCM channel enums, SoundWire helpers.
- Risks / study notes: BE fixup constrains rate but not format; channel-map helper rejects counts above 4, so higher-channel speaker paths would fail unless routed through different DAIs.

## `sources/bpf-next/sound/soc/renesas/Kconfig`
- Purpose: Kconfig menu defining Renesas/SuperH ASoC core drivers, board drivers, and dependency/select relationships.
- Important configuration: separates low-level units (`SND_SOC_SH4_*`, `SND_SOC_RCAR`, `SND_SOC_MSIOF`, `SND_SOC_RZ`) from boards (`SND_SH7760_AC97`, `SND_SIU_MIGOR`).
- Integration: Makefile targets are keyed off these symbols; several configs `select` helper subsystems such as `SND_SIMPLE_CARD`, `DMA_ENGINE`, `FW_LOADER`, `REGMAP_MMIO`.
- Risks / study notes: some options are arch-constrained while others permit `COMPILE_TEST`; selecting board options implicitly pulls codec/platform pieces.

## `sources/bpf-next/sound/soc/renesas/Makefile`
- Purpose: build manifest for Renesas ASoC objects.
- Important configuration: maps Kconfig symbols to object groups, including SH7760 DMA/HAC/SSI/FSI/SIU drivers, board files, `rcar/` subdirectory, and `rz-ssi.o`.
- Integration: object naming shows module boundaries, e.g. `snd-soc-siu` combines `siu_pcm.o siu_dai.o`, while R-Car and MSIOF live separately.
- Study notes: useful for finding translation units behind each config and for understanding that some drivers are composite modules rather than one-file modules.

## `sources/bpf-next/sound/soc/renesas/dma-sh7760.c`
- Purpose: PCM platform driver for SH7760 DMABRG audio DMA, handling two fixed hardware units with half/full-buffer IRQ driven period updates.
- Key symbols: `struct camelot_pcm` stores MMIO base, IRQ IDs, active substreams, period sizes/state; `camelot_pcm_hardware` forces exactly two periods with large minimum period size.
- Integration: component callbacks implement open/close/hw_params/prepare/trigger/pointer/pcm_new; hardware is indexed by CPU DAI id into `cam_pcm_data[]`.
- Dependencies: SH `dmabrg` API, direct MMIO register programming, ALSA PCM managed continuous buffer allocation.
- Risks / study notes: hard-coded physical MMIO addresses and direct `runtime->dma_area` programming assume platform-specific mappings; capture/playback `recv` naming is inverted/confusing; pointer reporting is coarse and just flips between period 0 and 1.

## `sources/bpf-next/sound/soc/renesas/fsi.c`
- Purpose: large driver for Renesas SH FSI/FSI2 serial audio blocks, supporting PIO and optional DMA playback, multiple clocking modes, SPDIF mode, and ALSA PCM/DAl integration.
- Key symbols: `struct fsi_priv`, `struct fsi_stream`, `struct fsi_clk`, `struct fsi_master`; handler abstraction `struct fsi_stream_handler` switches between PIO and DMA implementations; key public DAI ops are `startup`, `trigger`, `set_fmt`, `hw_params`.
- Integration: probe builds one `fsi_master` with ports A/B, parses OF/platform flags into per-port capabilities, requests a shared IRQ, then registers two DAIs (`fsia-dai`, `fsib-dai`) plus a PCM component.
- Dependencies: heavy direct register programming, runtime PM, DMAEngine or SuperH DMA API, OF match data distinguishing FSI1 vs FSI2 core layouts, `sound/sh_fsi.h` platform flags.
- Risks / study notes: only playback gets DMA handler promotion (`info->tx_id`); many operations depend on manual clock/divider search and hardware-specific assumptions; suspend/resume restarts active streams based on in-memory state, so state corruption would be painful.

## `sources/bpf-next/sound/soc/renesas/hac.c`
- Purpose: SuperH HAC AC97 DAI/component driver for SH7760/SH7780.
- Key symbols: low-level AC97 transaction helpers `hac_ac97_read()`, `hac_ac97_write()`, warm/cold reset routines, and `hac_hw_params()` which toggles 16-bit vs 20-bit DMA mode bits in `HACACR`.
- Integration: registers one or two DAIs (`hac-dai.0`, optional `.1`) and globally installs `snd_soc_set_ac97_ops(&hac_ac97_ops)` at probe time.
- Dependencies: direct MMIO through fixed base addresses, AC97 bus core, ALSA SoC AC97 component support.
- Risks / study notes: file explicitly documents a structural limitation: only the first AC97 unit is really usable because read/write callbacks lack unit context; read/write paths disable local IRQs and use busy waits, so latency sensitivity is high.

## `sources/bpf-next/sound/soc/renesas/migor.c`
- Purpose: board-level ASoC driver for the SH7722 Migo-R using WM8978 and SIU.
- Key symbols: custom external clock model `siumckb_clk` whose rate tracks `codec_freq`; `migor_hw_params()` programs WM8978 PLL/opclk, updates the synthetic clock, then sets SIU CPU DAI sysclk; `migor_hw_free()` reference-counts shutdown.
- Integration: statically defines one DAI link (`wm8978`), DAPM widgets/routes for headphone and microphones, and creates a legacy `"soc-audio"` platform device in module init.
- Dependencies: old SuperH clock framework (`clk_register`, `clkdev_create`), WM8978 codec constants, SIU CPU DAI name `"siu-pcm-audio"`.
- Risks / study notes: this is older board-file style code rather than DT/probe-driven design; global `use_count` and `codec_freq` make it effectively singleton.

## `sources/bpf-next/sound/soc/renesas/rcar/Makefile`
- Purpose: build manifest for Renesas R-Car/MSIOF audio drivers.
- Important configuration: `snd-soc-rcar` is a multi-object module composed of core, generation-specific logic, DMA, clocking (`adg`), SSI/SSIU/SRC/CTU/MIX/DVC/CMD/debugfs pieces; `snd-soc-msiof` is separate.
- Integration role: shows that `CONFIG_SND_SOC_RCAR` pulls an internally modular but externally single `snd-soc-rcar.o`.
- Study notes: useful map for locating functional areas when researching R-Car audio internals even though no source bodies are shown here.
