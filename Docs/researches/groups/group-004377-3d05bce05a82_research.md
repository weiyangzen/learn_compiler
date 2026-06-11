## `sources/bpf-next/sound/soc/qcom/lpass-hdmi.h`
- Purpose: HDMI/DisplayPort-specific LPASS register constants, bit encodings, address helper macros, and regmap-field aggregate structs shared by Qualcomm LPASS HDMI code.
- Important symbols: `LPASS_*` constants for legacy mode, DP audio bit width, sampling frequency, mute/reset flags, masks/shifts; address macros like `LPASS_HDMI_TX_CTL_ADDR(v)` and per-port channel/DMA helpers.
- Data model: small wrapper structs (`lpass_sstream_ctl`, `lpass_dp_metadata_ctl`, `lpass_hdmi_tx_ctl`, `lpass_hdmitx_dmactl`, `lpass_vbit_ctrl`) group `struct regmap_field *` handles by register function.
- Dependencies: `linux/regmap.h`; assumes `struct lpass_variant` members from `lpass.h`; exports `asoc_qcom_lpass_hdmi_dai_ops`.
- Integration role: this is the ABI between SoC-specific variant tables and generic HDMI stream/DMA control code.
- Risks/study notes: macro-heavy API means field/member naming must match variant struct exactly; bit constants are raw hardware values, so changing them is ABI-sensitive; `hdmi_DP_addr` capitalization is non-idiomatic and must stay consistent with callers.

## `sources/bpf-next/sound/soc/qcom/lpass-ipq806x.c`
- Purpose: SoC-specific LPASS CPU DAI driver for IPQ806x, split from the generic LPASS CPU code.
- Important symbols: `ipq806x_lpass_cpu_dai_driver` exposes one playback-only MI2S DAI; `ipq806x_data` fills `struct lpass_variant` with register bases/strides and field layouts; platform driver binds `"qcom,lpass-cpu"`.
- Clock/config flow: `ipq806x_lpass_init()` gets `ahbix-clk`, sets it to `LPASS_AHBIX_CLOCK_FREQUENCY`, then enables it; `exit()` disables it.
- DMA policy: `ipq806x_lpass_alloc_dma_channel()` always returns `IPQ806X_LPAIF_RDMA_CHAN_MI2S` for playback and rejects capture with `-EINVAL`; `free_dma_channel()` is a no-op.
- Dependencies: ALSA SoC core, clk framework, OF platform matching, generic LPASS hooks from `lpass.h` and register helpers from `lpass-lpaif-reg.h`.
- Integration role: plugs one concrete hardware layout into generic `asoc_qcom_lpass_cpu_platform_probe/remove`.
- Risks/study notes: capture is explicitly unimplemented even though WRDMA fields exist in the variant; only one DAI is exposed, so multi-port capability in the register map is not used here.

## `sources/bpf-next/sound/soc/qcom/lpass-lpaif-reg.h`
- Purpose: central register-address and bitfield macro layer for LPASS LPAIF I2S, IRQ, normal DMA, HDMI DMA, and codec-DMA register banks.
- Important symbols: address composers like `LPAIF_I2SCTL_REG_ADDR`, `LPAIF_IRQ*_REG`, `LPAIF_RDMA*`, `LPAIF_WRDMA*`; interrupt bit macros `LPAIF_IRQ_PER/XRUN/ERR`; control-value enums for loopback, bit width, burst, FIFO watermark, enable, dynamic clock.
- Abstraction pattern: macros route accesses by stream direction and DAI type, including HDMI (`LPASS_DP_RX`) and codec DMA via `is_cdc_dma_port()` / `is_rxtx_cdc_dma_port()`.
- Dependencies: relies on `struct lpass_variant` field layout, ALSA `SNDRV_PCM_STREAM_*`, and DAI ID helpers/constants declared elsewhere.
- Integration role: this header is the shared address/encoding contract used by all LPASS platform and SoC-specific code.
- Risks/study notes: ternary/token-pasting macros are dense and hard to debug; channel-start subtraction in WRDMA helpers assumes callers pass valid channel IDs; incorrect `dai_id` classification can silently route accesses to the wrong register bank.

## `sources/bpf-next/sound/soc/qcom/lpass-platform.c`
- Purpose: generic ALSA SoC PCM/platform driver for LPASS DMA-backed streams across MI2S, HDMI/DP, RXTX codec DMA, and VA codec DMA.
- Important symbols/configuration: three `snd_pcm_hardware` profiles (`lpass_platform_pcm_hardware`, `_rxtx_hardware`, `_va_hardware`); component ops implement open/close/hw_params/hw_free/prepare/trigger/pointer/mmap/new/suspend/resume/copy.
- Core flow:
  - `open()` allocates `lpass_pcm_data`, asks variant for a DMA channel, selects the right regmap/substream array by `dai_id`, resets DMACTL for MI2S/HDMI, and assigns runtime constraints.
  - `hw_params()` programs burst/FIFO/interface fields and derives `wpscnt` from bit width + channel count.
  - `prepare()` writes DMA base/buffer/period registers and enables DMA.
  - `trigger()` toggles DMA enable/dynamic clock and enables/disables the relevant IRQ bank.
  - IRQ handlers fan back into `lpass_dma_interrupt_handler()` for period/xrun/error processing.
- Dependencies: regmap/regcache, ALSA SoC PCM runtime helpers, DAI ID ranges from dt-bindings, variant field tables from `lpass.h`, register macros from `lpass-lpaif-reg.h`.
- Integration role: common execution engine beneath multiple SoC LPASS CPU drivers; variant data decides register shapes while this file owns runtime sequencing.
- Risks:
  - `case LPASS_CDC_DMA_VA_TX0 ... LPASS_CDC_DMA_VA_TX0` in `hw_params()` only covers one VA TX DAI ID, likely leaving higher VA TX IDs outside the intended branch.
  - Stop path for RXTX/VA codec DMA sets `val_irqen = LPAIF_IRQ_ALL(ch)` instead of `0`, unlike MI2S/HDMI, so IRQs may remain enabled after stop.
  - `lpass_platform_rxtxif_irq()` and `lpass_platform_vaif_irq()` do not check `regmap_read()` failure before using `irqs`.
- Study notes: `__lpass_get_dmactl_handle()`, `__lpass_get_id()`, and `__lpass_get_regmap_handle()` are the key dispatch helpers to understand first.

## `sources/bpf-next/sound/soc/qcom/lpass-sc7180.c`
- Purpose: SC7180 LPASS CPU/platform-machine driver definition, providing DAI inventory, DMA allocation policy, clocks, PM hooks, and a full `lpass_variant`.
- Important symbols: `sc7180_lpass_cpu_dai_driver[]` exposes Primary MI2S, Secondary MI2S, and HDMI/DP RX; variant `sc7180_data` defines all LPAIF/HDMI register offsets and reg fields.
- DMA policy: `sc7180_lpass_alloc_dma_channel()` allocates from `dma_ch_bit_map` for MI2S and `hdmi_dma_ch_bit_map` for HDMI, with separate playback/capture handling for MI2S WRDMA ranges; `free_dma_channel()` clears the matching bit.
- Clock/PM flow: `sc7180_lpass_init()` bulk-gets/enables three clocks from `clk_name`; system sleep PM ops re-enable/disable the same bulk clock set.
- Dependencies: generic LPASS probe/remove/shutdown hooks, `asoc_qcom_lpass_cpu_dai_ops`, `asoc_qcom_lpass_cpu_dai_ops2`, `asoc_qcom_lpass_hdmi_dai_ops`, DT binding `sc7180-lpass.h`.
- Integration role: concrete SoC description consumed by generic LPASS CPU/platform code; also enables HDMI-specific register-field wiring via `lpass-hdmi.h` structures.
- Risks/study notes: stream capabilities are narrowly fixed at 48 kHz with small format sets; correctness depends on the large `sc7180_data` field map matching hardware exactly, especially the HDMI control block.

## `sources/bpf-next/sound/soc/qcom/lpass-sc7280.c`
- Purpose: SC7280 LPASS CPU/platform-machine driver, extending the LPASS variant model to MI2S, HDMI/DP, RXTX codec DMA, and VA codec DMA.
- Important symbols: `sc7280_lpass_cpu_dai_driver[]` adds CDC DMA RX/TX and VA capture DAIs on top of MI2S/HDMI; `sc7280_data` includes normal DMA, HDMI DMA, RXTX codec DMA, and VA codec DMA field maps.
- DMA policy: `sc7280_lpass_alloc_dma_channel()` dispatches allocation by DAI family across four bitmaps; `free_dma_channel()` clears the matching bitmap entry.
- Clock/PM flow: one bulk clock (`"core_cc_sysnoc_mport_core"`) is enabled in init and toggled via system sleep PM callbacks.
- Dependencies: same generic LPASS hooks as SC7180, plus `asoc_qcom_lpass_cdc_dma_dai_ops`.
- Integration role: this is the most feature-rich LPASS variant in the subset; it drives the codec-DMA paths that `lpass-platform.c` special-cases.
- Risks:
  - In `sc7280_lpass_alloc_dma_channel()`, the `LPASS_CDC_DMA_RX0 ... LPASS_CDC_DMA_RX9` branch finds a channel but never calls `set_bit()`, unlike the other branches. That permits duplicate RX allocations and makes `free_dma_channel()` clear a bit that may never have been set.
  - File header comment still says `lpass-sc7180.c`, which is harmless but suggests copy-forward maintenance.
- Study notes: compare this variant against SC7180 to see how codec DMA support expands the base LPASS model.

## `sources/bpf-next/sound/soc/qcom/lpass.h`
- Purpose: shared LPASS internal header defining helper predicates, runtime state structs, variant description struct, limits, and exported LPASS driver entry points.
- Important symbols:
  - Limits: `LPASS_MAX_*`, buffer/channel masks for codec DMA.
  - Helpers: `is_cdc_dma_port()`, `is_rxtx_cdc_dma_port()`.
  - Runtime structs: `lpaif_i2sctl`, `lpaif_dmactl`, `lpass_data`, `lpass_variant`, `lpass_pcm_data`.
- `struct lpass_data`: central per-device state holding clocks, regmaps, IRQs, DMA-channel bitmaps, substream pointers, regmap-field handles, and HDMI/codec-DMA control groups.
- `struct lpass_variant`: hardware description table for register bases/strides, reg_fields, channel starts, clock names, DAI arrays, and SoC-specific callbacks.
- Dependencies: Linux clk/regmap/platform frameworks, Qualcomm sound dt-bindings, `common.h`, and `lpass-hdmi.h`.
- Integration role: this is the contract between generic LPASS logic and each SoC-specific implementation.
- Risks/study notes: `lpass_variant` is large and brittle, so partial initialization bugs are easy; fixed-size arrays in `lpass_data` cap supported ports/channels; packed DAI-ID range logic in the inline helpers is foundational to all register-bank dispatch.

## `sources/bpf-next/sound/soc/qcom/qdsp6/Makefile`
- Purpose: Kbuild recipe for the Qualcomm QDSP6 audio subsystem objects in this directory.
- Important symbols/configuration: composite objects `snd-q6dsp-common-y` and `snd-q6apm-y`; feature-gated objects added by `CONFIG_SND_SOC_QDSP6_*`.
- Dependencies: Kconfig selects which DSP service drivers build, including AFE, ADM, ASM, APM, PRM, USB, and LPASS clock/DAI pieces.
- Integration role: defines link composition boundaries, notably that `audioreach.o` is part of `snd-q6apm.o` and that `q6afe-dai.o` / `q6afe-clocks.o` are standalone modules under their respective configs.
- Risks/study notes: build behavior is entirely config-driven; if tracing symbol provenance, note whether code lands in a composite object or its own module.

## `sources/bpf-next/sound/soc/qcom/qdsp6/audioreach.c`
- Purpose: packet-construction and command-submission implementation for Qualcomm AudioReach/APM graphs and module configuration.
- Important symbols:
  - Packet allocators: `audioreach_alloc_pkt()`, `_alloc_cmd_pkt()`, `_alloc_apm_cmd_pkt()`, `_alloc_graph_pkt()`.
  - Sync command helpers: `audioreach_send_cmd_sync()`, `audioreach_graph_send_cmd_sync()`.
  - Media/config dispatch: `audioreach_set_media_format()`, `audioreach_send_u32_param()`, `audioreach_compr_set_param()`, `audioreach_shared_memory_send_eos()`.
  - Many packed local structs/macros compute exact payload sizes and alignment for DSP ABI.
- Graph building: `audioreach_alloc_graph_pkt()` sizes and lays out subgraph/container/module-list/module-prop/module-connection sections, then `audioreach_populate_graph()` walks linked lists to fill them.
- Module configuration: dedicated builders exist for display-port sink, codec DMA, I2S, PCM, shared memory, MFC, SAL, gain, speaker protection, and logging modules; `audioreach_set_media_format()` dispatches by `module_id`.
- Dependencies: APR/GPR transport, `q6apm` graph/service APIs, ALSA codec enums and DAI format flags, protocol constants from `audioreach.h`.
- Integration role: this is the userspace-independent DSP control plane for graph open/configure/start flows used by QDSP6 audio drivers.
- Risks:
  - `audioreach_set_default_channel_mapping()` only handles 1, 2, or 4 channels.
  - Many payload builders assume exact packed sizes/alignment; any struct drift breaks DSP ABI.
  - `speaker_protection_vi` allocates with `audioreach_alloc_apm_cmd_pkt()` and manually frees after send; most other builders use `__free(kfree)`, so this function is easier to regress during edits.
- Study notes: understand the payload-size macros first; almost every function is “compute packed size, allocate GPR/APM packet, fill param headers, send sync”.

## `sources/bpf-next/sound/soc/qcom/qdsp6/audioreach.h`
- Purpose: protocol/ABI header for AudioReach/APM/Q6 packet formats, module IDs, parameter IDs, graph/container/module data models, and exported helper prototypes.
- Important symbols/configuration:
  - Module IDs: PCM, I2S, gain, codec DMA, display port, SAL, speaker protection, decoders, shared-memory endpoints.
  - APM commands/params: graph open/start/stop/close, shared memory map/unmap, per-module config IDs.
  - Packed ABI structs: command headers, module param headers, media-format payloads, graph/subgraph/container/module connection records.
  - In-memory graph model: `audioreach_graph_info`, `audioreach_sub_graph`, `audioreach_container`, `audioreach_module`, `audioreach_module_config`.
- Dependencies: Linux APR types, ALSA/SOC types, UAPI `snd_ar_tokens.h`.
- Integration role: shared contract between AudioReach packet builders and the rest of the QDSP6 audio stack; binary compatibility depends on exact values and packed layouts here.
- Risks/study notes:
  - Duplicate macro definitions exist (`MODULE_ID_WR_SHARED_MEM_EP`, `APM_CONTAINER_CAP_ID_PP`).
  - Typo `PORT_ID_I2S_OUPUT` is part of the visible API surface.
  - Flexible-array packed structs and magic IDs make this header ABI-critical; even cosmetic refactors need care.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6adm.c`
- Purpose: Qualcomm QDSP6 ADM (Audio Device Manager) client driver handling COPP lifecycle and ASM-to-AFE routing via APR.
- Important symbols:
  - `struct q6copp`: per-open COPP state with refcount, DSP-assigned COPP ID, port/topology/rate/bit-width metadata, waitqueue, and result storage.
  - `struct q6adm`: global service state with APR handle, COPP bitmap/list, locks, and matrix-map wait/result.
  - Commands: `q6adm_open()`, `q6adm_close()`, `q6adm_matrix_map()`, internal `q6adm_device_open()` / `_close()`.
- Core flow: `q6adm_open()` looks for a matching existing COPP, else allocates a slot, sends `ADM_CMD_DEVICE_OPEN_V5`, and waits for `ADM_CMDRSP_DEVICE_OPEN_V5`; `q6adm_matrix_map()` sends session-to-COPP routing; callback updates per-COPP or global results.
- Dependencies: APR transport, Q6 core info, AFE port mapping, channel mapping helper, DSP errno definitions, OF child population.
- Integration role: bridges ALSA/Q6 frontends to DSP-side audio processing paths by creating and routing COPPs.
- Risks:
  - `q6adm_find_matching_copp()` ignores `channel_mode` and `acdb_id` even though both are part of `q6adm_open()` inputs and `struct q6copp`.
  - The same matcher can `kref_get()` multiple matching entries because it never breaks after finding one.
  - `q6adm_open()` only rejects negative `port_id`; upper-bound validation is left implicit.
- Study notes: token packing (`port_id << 16 | copp_idx`) is key to correlating APR responses back to COPP instances.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6adm.h`
- Purpose: small public interface for the ADM service wrapper.
- Important symbols: `ADM_PATH_PLAYBACK`, `ADM_PATH_LIVE_REC`, `MAX_COPPS_PER_PORT`, `NULL_COPP_TOPOLOGY`, `struct route_payload`, opaque `struct q6copp`, and the `q6adm_open/close/get_copp_id/matrix_map` prototypes.
- Dependencies: none beyond standard C types expected by consumers.
- Integration role: exposes just enough ADM API for other QDSP6 audio components to open COPPs and program stream routing.
- Risks/study notes: `route_payload` uses fixed-size arrays keyed by `MAX_COPPS_PER_PORT`; callers must keep `num_copps` within bounds because no type-level protection exists here.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe-clocks.c`
- Purpose: LPASS/Q6AFE clock provider registration table for DSP-controlled audio clocks and hardware vote clocks.
- Important symbols: `Q6AFE_CLK` macro populates `struct q6dsp_clk_init`; `q6afe_clks[]` lists MI2S, PCM, TDM, MCLK, codec-core, and vote clocks; `q6dsp_clk_q6afe` provides the descriptor and DSP callback hooks.
- Dependencies: `q6dsp-lpass-clocks.h` generic clock framework, `q6afe.h` DSP clock control functions, DT binding `qcom,q6afe.h`.
- Integration role: binds `"qcom,q6afe-clocks"` to `q6dsp_clock_dev_probe`, giving the kernel a logical clock provider backed by Q6AFE DSP commands.
- Risks/study notes: most clocks default to a hard-coded `19200000` rate in the table; vote clocks are represented differently via `Q6DSP_VOTE_CLK`, so consumers need to know whether they are setting a frequency or a hardware block vote.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe-dai.c`
- Purpose: Q6AFE DAI driver exposing many DSP AFE ports (HDMI, Slimbus, MI2S, TDM, codec DMA, USB) to ALSA SoC, plus DAPM topology wiring.
- Important symbols:
  - `q6afe_dai_data` holds per-port `q6afe_port *`, config unions, start state, and parsed DT private data.
  - Format/config ops: `q6slim_hw_params`, `q6hdmi_hw_params`, `q6i2s_hw_params/set_fmt`, `q6tdm_*`, `q6dma_*`, `q6afe_mi2s_set_sysclk`.
  - Lifecycle: `q6afe_dai_prepare()` configures a DSP port by DAI ID family, starts it, and marks it active; `shutdown()` stops it.
- DAPM integration: large static widget/route tables map ALSA stream names to AFE port widgets for playback/capture.
- DT parsing: `of_q6afe_parse_dai_data()` reads per-child `reg` plus MI2S SD-line masks and several TDM-specific properties into `priv[]`.
- Dependencies: Q6AFE/QDSP common helpers, dt-bindings for AFE port IDs, ALSA DAI/component APIs.
- Integration role: this is the front-door ASoC representation of DSP-side AFE ports, feeding config data into `q6afe_port_*` helpers.
- Risks:
  - `q6hdmi_hw_params()` has no default error for unsupported formats and only sets 16/24-bit widths.
  - `q6tdm_set_tdm_slot()` comment says HW supports 1-32 slots, but implementation only accepts 2/4/8/16.
  - `q6afe_mi2s_set_sysclk()` returns success (`0`) for unknown `clk_id`, which can hide misconfiguration.
- Study notes: the DAI ID ranges drive almost every switch; understanding those ranges is more important than reading the long widget/route tables line by line.
