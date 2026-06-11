## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe.c`
- Purpose: Qualcomm QDSP6 AFE APR service driver. It translates Linux-side port/clock operations into AFE APR packets, manages per-port state, and starts/stops hardware-facing audio endpoints.
- Important symbols/config: `struct q6afe`, `struct q6afe_port`, `port_maps[]`, `afe_apr_send_pkt()`, `q6afe_port_get_from_id()`, `q6afe_port_start()`, `q6afe_port_stop()`, and the many `AFE_PORT_ID_*` / `AFE_PARAM_ID_*` constants. `TIMEOUT_MS` gates all synchronous APR waits.
- Dependencies: APR transport (`linux/soc/qcom/apr.h`), ADSP service-version helper `q6core_get_svc_api_info()`, ALSA DAI format macros, and port IDs from `dt-bindings/sound/qcom,q6afe.h`.
- Integration role: backend control plane for MI2S, SLIMbus, TDM, HDMI/DP, codec DMA, USB, and LPASS clock voting. Other qdsp6 audio drivers obtain `q6afe_port` handles, populate `port->port_cfg`, then call start/stop/clock helpers.
- Risks: synchronous command path serializes on one `afe->lock`, so one stalled DSP response blocks all AFE commands; `q6afe_vote_lpass_core_hw()` takes `client_handle` output but never stores anything into it; `q6afe_usb_port_prepare()` only fills sample/width/channel fields while later USB helpers use `endian` and `service_interval` fields that are not exposed in public `q6afe_usb_cfg`; `q6afe_cdc_dma_port_prepare()` only sets `active_channels_mask` when caller passes zero, leaving caller-provided nonzero masks ignored.
- Study notes: the file is mostly ABI description plus packet builders. The main flow is `prepare config -> set param(s) -> device start`, with APR callback demultiplexing responses by `hdr->token` into the matching `q6afe_port`.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe.h`
- Purpose: public AFE API/header for other Qualcomm audio drivers.
- Important symbols/config: clock ID namespace (`Q6AFE_LPASS_CLK_ID_*`), clock attribute constants, per-interface config structs (`q6afe_hdmi_cfg`, `q6afe_slim_cfg`, `q6afe_i2s_cfg`, `q6afe_tdm_cfg`, `q6afe_cdc_dma_cfg`, `q6afe_usb_cfg`), and exported helpers such as `q6afe_port_get_from_id()`, `q6afe_port_set_sysclk()`, and LPASS vote functions.
- Dependencies: `../common.h` for LPASS port enums and shared kernel/ALSA types.
- Integration role: stable interface boundary between machine/DAI drivers and the AFE transport implementation in `q6afe.c`.
- Risks: public `struct q6afe_usb_cfg` exposes only sample-rate/bit-width/channel count, but `q6afe.c` internally expects more USB fields (`endian`, `service_interval`); duplicated clock/channel constants overlap with other qdsp6 headers, so divergence would be hard to detect.
- Study notes: this header defines the caller-visible contract; when studying AFE users, check which of these config structs they fill before calling `*_prepare()`.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm-dai.c`
- Purpose: ALSA front-end DAI driver for the newer AudioReach/APM path, covering PCM playback/capture and compressed offload playback.
- Important symbols/config: `struct q6apm_dai_rtd`, `q6apm_dai_prepare()`, `q6apm_dai_ack()`, `event_handler()`, `event_handler_compr()`, `q6apm_dai_compr_set_params()`, and the PCM/compress hardware limit tables. `SID_MASK_DEFAULT` derives high address bits from the `iommus` DT entry.
- Dependencies: `q6apm.h` graph/memory APIs, ALSA PCM/compress APIs, DMA mapping, and AudioReach media-format helpers.
- Integration role: user-facing FE component that opens an APM graph per substream, maps the ring buffer into DSP-visible shared memory, pushes media format, allocates DSP fragment metadata, and drives read/write completions from graph callbacks.
- Risks: `q6apm_dai_prepare()` logs failure from `q6apm_graph_media_format_pcm()` but does not abort immediately; `q6apm_dai_compr_get_caps()` advertises MP3/AAC/FLAC/OPUS, but `q6apm_dai_compr_get_codec_caps()` only populates MP3 caps; `q6apm_dai_compr_open()` leaks the opened graph if `snd_dma_alloc_pages()` fails; playback queuing relies on `ack()` and `queue_ptr` math, so ALSA appl_ptr drift directly affects buffer submission.
- Study notes: the FE path is “graph-centric”: open graph in `open`, configure/start in `prepare`, kick playback via `ack`, and use asynchronous write/read-done callbacks to advance ALSA periods.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm-lpass-dais.c`
- Purpose: AudioReach/APM backend DAI driver for LPASS-facing ports such as HDMI/DP, MI2S, codec DMA, and similar non-FE endpoints.
- Important symbols/config: `struct q6apm_lpass_dai_data`, per-port `graph[]` and `module_config[]`, `q6dma_set_channel_map()`, `q6hdmi_hw_params()`, `q6apm_lpass_dai_prepare()`, and `q6apm_lpass_dai_trigger()`.
- Dependencies: port IDs from `q6dsp-lpass-ports.h` and DT bindings, graph APIs from `q6apm.h`, and AudioReach module configuration utilities.
- Integration role: binds static LPASS DAI descriptors to APM graph operations; machine drivers call standard DAI ops, and this layer translates them into graph-open/media-format/prepare/start/stop for each hardware endpoint.
- Risks: graph storage is indexed by `dai->id`, so correctness depends on `dai->id < APM_PORT_MAX`; `q6apm_lpass_dai_prepare()` assumes `graph[dai->id]` is already available for capture because `startup()` must have run first; `q6dma_set_channel_map()` mutates cached per-port config with no explicit reset on close.
- Study notes: playback graphs are opened lazily in `prepare`, capture graphs in `startup`; the comment explicitly calls out source-before-sink ordering requirements for DSP graph loading.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm.c`
- Purpose: core Audio Process Manager driver built on GPR/AudioReach. It owns graph metadata caches, graph lifecycle commands, shared-memory mapping, and per-graph port callbacks.
- Important symbols/config: global `g_apm`, `q6apm_send_cmd_sync()`, `q6apm_get_audioreach_graph()`, `audioreach_graph_mgmt_cmd()`, `q6apm_graph_open()/close()/prepare()/start()/stop()`, `q6apm_map_memory_fixed_region()`, `q6apm_write_async()`, and `graph_callback()`.
- Dependencies: GPR transport, AudioReach packet allocators and topology parser, ALSA component registration, `idr` caches for graphs/subgraphs/containers/modules.
- Integration role: shared service layer under both `q6apm-dai.c` and `q6apm-lpass-dais.c`. It converts graph IDs into cached AudioReach graph descriptions, allocates graph-local GPR ports, and handles DSP-side buffer-done notifications.
- Risks: `q6apm_get_audioreach_graph()` sends the graph-open packet but ignores the return code; `q6apm_graph_stop()` decrements `start_count` without guarding underflow on mispaired stop calls; `graph_callback()` trusts buffer-token indexing into `rx_data.buf` / `tx_data.buf`; global singleton `g_apm` means only one active APM service instance is modeled.
- Study notes: there are two graph objects: `audioreach_graph` is the shared cached topology, while `q6apm_graph` is a per-open runtime wrapper with callback state, shmem IID, and port handle.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm.h`
- Purpose: public header for the APM/AudioReach runtime.
- Important symbols/config: callback/event constants (`APM_CLIENT_EVENT_*`), token packing masks, `struct q6apm`, `struct q6apm_graph`, `struct audioreach_graph_data`, and exported graph/memory/media-format helpers.
- Dependencies: GPR/APR types, ALSA types, `audioreach.h`, and shared LPASS port enums from `../common.h`.
- Integration role: contract used by FE/BE DAI drivers and any helper code that needs to open graphs, map DMA buffers, or submit shared-memory read/write packets.
- Risks: duplicates channel constants already present in `q6dsp-common.h`; exposes some internal runtime structure fields, which makes later refactoring harder.
- Study notes: the API boundary is intentionally small: open/close graph, configure media format, map memory, submit I/O, and query hw pointer.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6asm-dai.c`
- Purpose: ALSA FE DAI driver for the legacy ASM path, supporting PCM playback/capture plus compressed playback offload with more codec types than the APM FE.
- Important symbols/config: `struct q6asm_dai_rtd`, `Q6ASM_FEDAI_DRIVER()` template, `event_handler()`, `compress_event_handler()`, `q6asm_dai_prepare()`, `q6asm_dai_ack()`, `q6asm_dai_compr_set_params()`, and DT-driven `of_q6asm_parse_dai_data()`.
- Dependencies: `q6asm.h` session APIs, `q6routing.h` stream-routing hooks, ALSA PCM/compress core, DMA APIs, and `dt-bindings/sound/qcom,q6asm.h`.
- Integration role: instantiates up to eight multimedia FE DAIs, opens one `audio_client` per stream, configures ASM session format/routing, and streams buffers via async read/write completions.
- Risks: `q6asm_dai_hw_params()` has no rejecting `default` case, so unsupported PCM formats can leave `bits_per_sample` unset; several hw-constraint failures are logged but not always fatal in `open()`; `q6asm_dai_compr_get_caps()` advertises FLAC/WMA/ALAC/APE, but codec-specific caps are only returned for MP3; next-track gapless handling spans `trigger`, `set_metadata`, and event callbacks, making ordering-sensitive bugs likely.
- Study notes: unlike APM FE, the ASM FE must also register session routing through `q6routing_stream_open()` and uses a fixed DSP stream ID of 1 inside each allocated ASM session.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6asm.c`
- Purpose: legacy ASM APR service driver. It allocates per-session `audio_client` objects, maps memory, sends stream/session control commands, configures codec/media blocks, and demultiplexes APR callbacks.
- Important symbols/config: `struct q6asm`, `struct audio_client`, `q6asm_audio_client_alloc()`, `q6asm_map_memory_regions()`, `q6asm_open_write()`, `q6asm_open_read()`, `q6asm_media_format_block_multi_ch_pcm()`, `q6asm_write_async()`, `q6asm_read()`, and the service callback pair `q6asm_stream_callback()` / `q6asm_srvc_callback()`.
- Dependencies: APR transport, `q6core_get_svc_api_info()` indirectly in probe setup, channel mapping helper `q6dsp_map_channels()`, and ALSA codec/profile enums from UAPI.
- Integration role: lower transport/runtime layer used by `q6asm-dai.c`. It turns FE stream operations into actual ASM packet sequences and maintains DSP-visible buffer bookkeeping per playback/capture port.
- Risks: session table is global inside one service instance and 1-based, so misuse of session IDs is easy; `q6asm_map_memory_regions()` silently returns success if buffers are already allocated, which can mask stale-state bugs; `q6asm_stream_callback()` interprets write-done payload via `result->opcode/status` address checks, so payload ABI changes would break it badly; memory-map wait logic is shared through `q6asm->mem_wait`, increasing coupling between clients.
- Study notes: control commands split into two synchronization paths: `q6asm_ac_send_cmd_sync()` waits on `ac->cmd_wait` for stream/session control, while shared-memory map/unmap waits on the service-level `mem_wait`.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6asm.h`
- Purpose: public API/header for the ASM runtime.
- Important symbols/config: command/event constants (`CMD_*`, `ASM_CLIENT_EVENT_*`), stream mode enum (`LEGACY_PCM_MODE`, etc.), token masks, codec config structs (`q6asm_flac_cfg`, `q6asm_wma_cfg`, `q6asm_alac_cfg`, `q6asm_ape_cfg`), and exported session/buffer helpers.
- Dependencies: `q6dsp-common.h` for PCM channel constants and shared types.
- Integration role: interface consumed by `q6asm-dai.c` and possibly machine drivers that need direct session control.
- Risks: some exported APIs are tightly coupled to internal packet semantics, so callers must already understand ASM stream/session distinctions; header exposes only opaque `struct audio_client`, which is good for isolation but means lifetimes are entirely API-driven.
- Study notes: the header mirrors the layering in `q6asm.c`: allocate client, open stream, set media format, map memory, run/pause/eos, then free.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6core.c`
- Purpose: minimal AVCS/q6core service that checks ADSP readiness and caches DSP service/API version tables.
- Important symbols/config: global `g_core`, `q6core_callback()`, `q6core_get_fwk_versions()`, `q6core_get_svc_versions()`, `__q6core_is_adsp_ready()`, `q6core_get_svc_api_info()`, and `q6core_is_adsp_ready()`. Timeouts are `ADSP_STATE_READY_TIMEOUT_MS` and `Q6_READY_TIMEOUT_MS`.
- Dependencies: APR transport and DSP error codes from `q6dsp-errno.h`.
- Integration role: shared support service for other qdsp6 drivers, especially `q6afe.c` and `q6asm.c`, which query API versioning or gate behavior on ADSP readiness.
- Risks: `q6core_get_svc_api_info()` returns `0` when `!g_core` or `!ainfo`, which does not match its documented error behavior; callbacks `kmemdup()` entire version payloads and rely on one-time lazy fetch to avoid leaks; singleton `g_core` means multi-instance support is not modeled.
- Study notes: version discovery prefers the newer framework-version command and falls back to older service-version tables when unsupported.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6core.h`
- Purpose: tiny public header for q6core readiness/version helpers.
- Important symbols/config: `struct q6core_svc_api_info`, `q6core_is_adsp_ready()`, and `q6core_get_svc_api_info()`.
- Dependencies: standard integer types only through included users.
- Integration role: lightweight dependency point so other qdsp6 modules do not need q6core internals.
- Risks: none visible beyond the narrow API shape.
- Study notes: this header is strictly a query API; there are no lifecycle or registration entry points exposed.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-common.c`
- Purpose: small helper library for PCM channel mapping and HDMI channel-allocation translation.
- Important symbols/config: `q6dsp_map_channels()` and `q6dsp_get_channel_allocation()`, plus the `PCM_CHANNEL_*` semantic mapping defined in the paired header.
- Dependencies: only generic kernel helpers and the paired header.
- Integration role: reused by both ASM and APM code when building PCM media-format blocks or HDMI configuration.
- Risks: `q6dsp_map_channels()` supports 1,2,3,4,5,6,8 channels but not 7, while `q6dsp_get_channel_allocation()` does support 7-channel HDMI; callers must handle `-EINVAL` explicitly for unsupported layouts.
- Study notes: mappings are hard-coded DSP/HDMI conventions, not negotiated dynamically.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-common.h`
- Purpose: shared channel-count/channel-position definitions and helper prototypes for qdsp6 audio drivers.
- Important symbols/config: `PCM_MAX_NUM_CHANNEL`, `PCM_CHANNEL_*`, `q6dsp_map_channels()`, and `q6dsp_get_channel_allocation()`.
- Dependencies: generic kernel types.
- Integration role: common vocabulary for PCM media-format builders across multiple transport stacks.
- Risks: the same channel constants also appear in other headers (`q6apm.h`), so keeping them aligned matters.
- Study notes: this is the lowest-level shared header in the subset.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-errno.h`
- Purpose: numeric ADSP error-code definitions used when APR/GPR services report DSP-side failures.
- Important symbols/config: `ADSP_EOK`, `ADSP_EUNSUPPORTED`, `ADSP_ENOTREADY`, `ADSP_ENOMEMORY`, and the rest of the DSP status namespace.
- Dependencies: generic kernel headers only.
- Integration role: lets service drivers compare raw DSP return codes and adapt feature probing or error logging.
- Risks: header is definition-only; behavior depends on all callers preserving raw DSP status values instead of collapsing them too early.
- Study notes: feature probing in `q6core.c` explicitly checks `ADSP_EUNSUPPORTED`.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-clocks.c`
- Purpose: common-clock-framework provider that exposes DSP-controlled LPASS clocks or LPASS hardware votes as Linux clocks.
- Important symbols/config: `struct q6dsp_clk`, `struct q6dsp_cc`, `clk_q6dsp_prepare()/unprepare()`, `clk_vote_q6dsp_block()/clk_unvote_q6dsp_block()`, `q6dsp_of_clk_hw_get()`, and `q6dsp_clock_dev_probe()`. Clocks with `rate != 0` use set/unset semantics; clocks with `rate == 0` use vote/unvote semantics.
- Dependencies: CCF APIs, DT clock provider APIs, and callback descriptors from `q6dsp-lpass-clocks.h`.
- Integration role: adapts SoC-specific LPASS clock operations provided by a descriptor into a generic OF clock provider consumable by other drivers.
- Risks: `q6dsp_of_clk_hw_get()` mutates `clk->attributes` on a shared `q6dsp_clk` object each time a phandle is resolved, so multiple consumers requesting the same clock ID with different attributes can interfere; rate changes are cached locally and only applied on `prepare()`.
- Study notes: this file is intentionally generic; the real DSP operations come from the matched `q6dsp_clk_desc`.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-clocks.h`
- Purpose: descriptor/header for SoC-specific LPASS clock providers built on `q6dsp-lpass-clocks.c`.
- Important symbols/config: `struct q6dsp_clk_init`, `Q6DSP_VOTE_CLK()`, `struct q6dsp_clk_desc`, and `q6dsp_clock_dev_probe()`.
- Dependencies: standard kernel types and whichever driver supplies the descriptor callbacks.
- Integration role: separates generic registration logic from SoC-specific clock ID tables and `lpass_set_clk` / `lpass_vote_clk` / `lpass_unvote_clk` implementations.
- Risks: `char *name` is mutable even though names are effectively constant; callback interface assumes the implementation can interpret both vote IDs and rate-programmed IDs.
- Study notes: this header is a configuration schema more than an API surface.

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.c`
- Purpose: static registry of LPASS/AFE DAI descriptors plus helper functions to translate DT IDs to DAI names and to attach the correct `snd_soc_dai_ops` set per port type.
- Important symbols/config: large mutable `q6dsp_audio_fe_dais[]` table, generator macros for MI2S/TDM/DP/codec-DMA DAIs, `q6dsp_audio_ports_of_xlate_dai_name()`, and `q6dsp_audio_ports_set_config()`.
- Dependencies: ALSA SoC types, port IDs from `dt-bindings/sound/qcom,q6afe.h`, and per-port op-set config from `q6dsp-lpass-ports.h`.
- Integration role: shared DAI-description source for LPASS-facing drivers such as `q6apm-lpass-dais.c`; callers provide op tables and receive a populated `snd_soc_dai_driver` array.
- Risks: `q6dsp_audio_fe_dais[]` is a global mutable array, and `q6dsp_audio_ports_set_config()` rewrites its `ops` fields in place, so multiple consumers with different configs would race/share state; name translation is linear search over the whole table.
- Study notes: the file is mostly declarative data. The important runtime logic is the `id`-range switch in `q6dsp_audio_ports_set_config()`, which classifies each port into HDMI, SLIMbus, I2S, TDM, DMA, or USB op families.
