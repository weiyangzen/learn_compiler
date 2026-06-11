## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_params.c`
Generated host-side ISP parameter marshaling. Main role is to copy fields from `struct ia_css_isp_parameters` into per-binary DMEM/VMEM/VAMEM slots using offsets from `stage->binary->info->mem_offsets`, then mark `isp_params_changed` plus `isp_mem_params_changed[pipe_id][stage_num][mem]` so later commit code knows which memories need upload. `ia_css_kernel_process_param[]` is the ABI-critical dispatch table: its order must match `enum ia_css_parameter_ids`. The second half is generated get/set accessors for each config block; setters only copy host config and flip `config_changed[...]`, with shared backing for some IDs (`nr` updates both `BNR` and `NR`; `s3a` updates `BH` and `S3A`; SDIS setters fan out across four IDs). Risks: table order drift vs enum/order in generated offsets, silent no-op when `size==0`, and partial kernels like `aa`, `uds`, `bds` that write fields directly instead of using a dedicated encoder.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_params.h`
Generated declarations for the parameter system. `enum ia_css_parameter_ids` defines the stable index space consumed by `ia_css_kernel_process_param[]`, `config_changed[]`, and offset tables; `struct ia_css_memory_offsets` mirrors binary layout by memory bank (`dmem`, `vmem`, `hmem0`, `vamem0/1/2`). With `IA_CSS_INCLUDE_PARAMETERS`, it exposes all setter entry points plus `ia_css_get_configs()`/`ia_css_set_configs()` bulk helpers. Risk is tight coupling: any binary layout or enum reorder must be regenerated everywhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_states.c`
Generated state initialization for kernels that require persistent ISP state memory. Each initializer reads `binary->info->mem_offsets.offsets.state`, then zeroes or calls a kernel-specific `ia_css_init_*_state()` into `IA_CSS_PARAM_CLASS_STATE` memory; `ia_css_kernel_init_state[]` is the dispatch table keyed by `enum ia_css_state_ids`. Integration point is binary startup/reset, not per-frame update. Risks: wrong offset bank or stale state table order would corrupt runtime filter history.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_states.h`
Generated state metadata header. `enum ia_css_state_ids` names the kernels with persistent state, and `struct ia_css_state_memory_offsets` describes where each state blob lives in VMEM or DMEM. Under `IA_CSS_INCLUDE_STATES` it exports `ia_css_kernel_init_state[]` for startup code. This is the state-side analogue of `ia_css_isp_params.h`, so generator consistency matters.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_metadata.h`
Public metadata buffer API for sensor embedded data. Core types are `ia_css_metadata_config` (input format + resolution), `ia_css_metadata_info` (resolved stride/size), and `ia_css_metadata` (layout + CSS address + exposure id). `ia_css_metadata_allocate/free` are ownership boundaries for metadata buffers; `static_assert` guards ABI size stability. Study note: this is host-facing only, but `exp_id` links metadata to frame/event tracking.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mipi.h`
Single public sizing helper for MIPI frame buffers. `ia_css_mipi_frame_calculate_size()` combines frame dimensions, `atomisp_input_format`, optional SOL/EOL packets, and embedded-data words into a 32-byte-word buffer size. It depends on stream format and input port definitions and likely feeds `ia_css_stream_config.mipi_buffer_config`. Risk is format/bpp mismatch with actual CSI packing.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mmu.h`
Minimal public MMU control surface. `ia_css_mmu_invalidate_cache()` exists so host code can flush the CSS-side TLB whenever page tables change. Integration is low-level memory management around buffer mapping. Failure mode is stale translations and hard-to-debug DMA faults.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mmu_private.h`
Private MMU programming hook. `sh_css_mmu_set_page_table_base_index(hrt_data)` sets the L1 page-table base after power-up and is documented as one-shot/protected afterward. Depends on `system_local.h` for `hrt_data`. Risk: base is an index, not necessarily a byte address, matching the hardware-property flag elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_morph.h`
Allocator/free API for geometric distortion correction morph tables. Uses opaque `struct ia_css_morph_table` from `ia_css_types.h`, parameterized by width/height. Integration is through `ia_css_isp_config.morph_table`, where lifetime must outlive use because config comments say only pointers are copied. Risk is host ownership rather than deep-copy semantics.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_pipe.h`
Internal pipe representation and per-mode binary bundles. `struct ia_css_pipe` owns config/info, pipeline graph, stream backpointer, staging frame infos, continuous-capture buffers, metadata buffers, mode-specific unions (`preview/video/capture/yuvpp`), and a unique `pipe_num` reused as pipeline/thread id. `sh_css_param_update_isp_params()` is the internal bridge from host params to live ISP state; `ia_css_pipe_map_queue()` likely connects buffer queues. Risks: large mutable struct with per-mode unions, shared child-pipe pointers, and pipe/thread identity coupling.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_pipe_public.h`
Public CSS pipe API and user-visible configuration model. `ia_css_pipe_config` defines mode/version, input/output resolutions, DVS/TNR/DZ toggles, and a pointer to `ia_css_isp_config`; `ia_css_pipe_info` reports resolved output/grid/shading info after creation. Major operations are create/destroy/info, ISP config update, IRQ mask control, buffer enqueue/dequeue, optional BCI scaler LUT override, DVS capability query, and output-format override. Risks: several comments mark deprecated or mode-specific behavior, and many fields are only meaningful on certain ISP generations.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_prbs.h`
Public config for pseudo-random bit sequence input mode. `enum ia_css_prbs_id` plus `struct ia_css_prbs_config` carry generator identity, blanking, and seeds. Marked deprecated/non-portable, so it is mainly legacy input-system glue. Risk is API drift because `N_CSS_PRBS_IDS` must be kept in sync manually.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_properties.h`
Hardware capability query surface. `struct ia_css_properties` currently reports `gdc_coord_one`, whether MMU L1 base is an index (`l1_base_is_index`), and `vamem_type`; `ia_css_get_properties()` fills it. Integration is with low-level code that must interpret addresses or VAMEM layout correctly. Small API, but ABI-sensitive.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_shading.h`
Allocator/free API for shading tables. `ia_css_shading_table_alloc()` and `_free()` manage opaque `struct ia_css_shading_table` used by lens shading correction. Like morph tables, these are referenced via pointers in `ia_css_isp_config`, so caller lifetime matters. Study note: actual shading semantics are in `ia_css_types.h`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream.h`
Internal stream object. `struct ia_css_stream` ties together public stream config/info, RX/CSI config, an array of pipes, continuous-capture flags, live `ia_css_isp_parameters` storage, and runtime booleans like `started`. Helper functions expose specific binaries (shading/DVS/3A), coefficient extraction, parameter init/uninit, and testing hooks. Risk area is shared ownership across stream, pipes, and per-frame parameter blocks.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream_format.h`
Tiny format utility header. `ia_css_util_input_format_bpp()` maps `atomisp_input_format` plus two-pixels-per-clock mode to an effective bits-per-pixel. It depends directly on the platform header from the kernel include tree. This is foundational for buffer sizing and MIPI calculations, so format-table correctness matters.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream_public.h`
Public stream API and configuration model. `ia_css_stream_config` is broad: input mode/source, channel id, per-isys stream descriptors, input format/order, raw-buffering, continuous capture, MIPI buffer config, metadata config, and HALv3 raw-locking knobs; APIs cover stream create/start/stop/destroy, info, continuous capture controls, test-frame injection, per-stream/per-pipe ISP config updates, continuous raw-frame allocation/update, raw-frame unlock, and capture-pipe digital zoom toggle. Integration-wise this is the top-level orchestration surface above pipes. Risks: many mode/generation-specific semantics, deprecated fields, and asynchronous ownership around continuous buffers and locked raw frames.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_timer.h`
Simple timer/timestamp ABI. Defines `clock_value_t`, `ia_css_clock_tick`, `ia_css_time_meas`, a small event enum, and `ia_css_timer_get_current_tick()`. `SIZE_OF_*` macros imply layout stability matters, likely across firmware/host boundaries. Minimal surface, but time values are 32-bit and can wrap.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_types.h`
Central public type hub and one of the most integration-heavy headers. It pulls in all kernel-specific config/table types, defines common primitives (`ia_css_ptr`, resolution/coordinate/vector/data descriptors), shading/grid/morph/DVS/capture config structures, and the large pointer-based `struct ia_css_isp_config` used throughout pipe/stream APIs. Important notes are in comments: many config pointers are deep-copied on set/get, but shading/morph pointers are not; shading info encodes hardware-specific geometry in Bayer-quad units. Risks are high: this is effectively the host/API ABI, spans multiple ISP generations, and mixes opaque ownership with generation-specific fields.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_version.h`
Public version-query API. `MAX_VERSION_SIZE` gives a generous buffer bound; `ia_css_get_version()` returns a composed CSS version string and, if firmware is loaded, appends FW version. Integration is diagnostic/user-visible, not runtime control. Risk is buffer sizing if callers ignore `max_size`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_version_data.h`
Generated version constants for ISP2400 and ISP2401 builds. Strings embed release tag, API version, git revision, SDK path, and user. This is compile-time metadata consumed by version-reporting code. Study note: useful for provenance when matching binary blobs to host code.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/if_defs.h`
Very small input-formatter request code header. `HIVE_IF_FRAME_REQUEST`, `HIVE_IF_LINES_REQUEST`, and `HIVE_IF_VECTORS_REQUEST` look like fixed protocol tokens for IF interactions. No functions; pure hardware/protocol constants. ABI risk is low but any change breaks firmware/register contracts.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_formatter_subsystem_defs.h`
Register/bit definitions for the input formatter subsystem. It names LUT registers, reset indices, IRQ bit order, and slave soft-reset bit positions. These constants are the compile-time contract for low-level MMIO programming. Risk is all in silent hardware misprogramming if indices drift from RTL/spec.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_selector_defs.h`
Register and IRQ definitions for the input selector/sync generator/TPG/PRBS block. It covers sync generator control, PRBS/TPG programming, channel/format selectors, reset bits, and observed counters. Integration role is hardware setup for synthetic or routed input streams. Study note: bit-width macros at top allow platform overrides.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_switch_2400_defs.h`
Compact helper macro/constants for ISP2400 input switching LUT encoding. `_HIVE_INPUT_SWITCH_GET_LUT_REG_ID` and `_GET_LUT_REG_LSB` map channel/format combinations into LUT register slots; select constants name routing targets like primary IF, secondary IF, or stream-to-memory. This is pure routing ABI. Risk is off-by-one in format bucket logic around `fmt_type >= 16`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_ctrl_defs.h`
Large register/token definition header for the input-system controller FSM. It specifies MMIO register ids/reset values/widths plus the command and acknowledge token layouts for capture, acquisition, and overrule flows. Integration-wise this is the protocol contract between host and input-system control logic. High-risk area: token bitfield indices and port ids must exactly match firmware/hardware decoding.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_defs.h`
Hardware-definition header for the broader input system. It names CSI modes, global-purpose registers, reset bits, stream-monitor ports, IRQ bits, and fixed DMA settings. This is foundational for bring-up and error handling around ISYS. Study note: comments show some evolution of sub-controller reset granularity.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_global.h`
Top-level error enum for input-system APIs plus inclusion of ISP2400/2401 specific global headers. `input_system_err_t` spans both generic legacy errors and newer 2401 channel/port lifecycle failures. Integration role is cross-generation error normalization. Risk is that public meaning depends on which per-generation headers supply the rest of the types/constants.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_local.h`
Private/local input-system type layer. It defines local enums, forward declarations, control-network configs, input-switch configs, RX mode/compression enums, and `struct rx_cfg_s` describing per-port receive setup (`mode`, port id, timeout counters, `is_two_ppc`). It bridges generic code to generation-specific headers via trailing includes. Risks: dense low-level type indirection and mixed 2400/2401 assumptions in one header.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_private.h`
Thin aggregation header for per-generation private input-system internals. It simply includes `isp2401_input_system_private.h` and `isp2400_input_system_private.h`. Its role is build-time multiplexing, not logic. Study note: actual behavior is hidden in unavailable generation-specific headers.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_public.h`
Public aggregation header for input-system APIs, currently only including `isp2400_input_system_public.h`. This suggests the externally exposed input-system API is generation-specific and incomplete here. Risk is that consumers may accidentally depend on 2400-only surface area.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/irq_controller_defs.h`
Generic IRQ controller register index/alignment definitions. Names edge/mask/status/clear/enable and stream-output enable registers plus `_HRT_IRQ_CONTROLLER_REG_ALIGN`. Pure low-level MMIO contract used by HRT helpers. No logic, but wrong indices would break interrupt handling globally.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/irq_types_hrt.h`
Maps hardware IRQ bit ids into an `hrt_isp_css_irq_t` enum for host-runtime code. Values are sourced from system definitions like `HIVE_GP_DEV_IRQ_*`, and a small status enum reports controller query results. Integration role is type-safe interrupt selection across GPIO, SP/ISP/ISYS, MMU, timers, DMA, and monitors. Risk: the enum is only as correct as the imported bit macros.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2.host.c`
AA kernel host defaults only. Exposes `default_aa_config` and `default_baa_config`, both with `strength=8191` even though comments say the default should be `0`; that mismatch is the main study point. No encoder here because `ia_css_process_aa()` writes the DMEM field directly in generated code. Risk is semantic confusion between “effective default” and “documented default”.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2.host.h`
AA host-side declarations. It exports the two default configs and includes both public types and ISP parameter layout. Integration is minimal but required by generated param code and any default-config initialization. Stable dependency header.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_param.h`
ISP-side packed parameter definition for AA. `struct sh_css_isp_aa_params` contains a single signed `strength` field. This exact layout is written by `ia_css_process_aa()` and likely consumed directly by ISP code. ABI-sensitive despite being trivial.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_types.h`
Public AA config type. `struct ia_css_aa_config` contains `u16 strength`, documented as `u0.13`, range `[0,8191]`, default `0`; it serves both YUV AA and Bayer AA. Integration point is `ia_css_isp_config` via `aa_config`/`baa_config`. Risk is mismatch between documentation and host default constants.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr.host.c`
ANR v1 host implementation. Provides a rich `default_anr_config` but `ia_css_anr_encode()` currently writes only `threshold` into `sh_css_isp_anr_params`, so most table fields are host-only or unused by this kernel revision. Also includes dump/debug helpers. Main risk is assuming `thresholds[]`/`factors[]` affect ISP behavior when visible encoding does not use them.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr.host.h`
ANR v1 host header. Exports the default config plus encode/dump/debug entry points and parameter/layout types. This is consumed by generated parameter processing. Straightforward but ABI-relevant because it bridges public config to ISP param struct.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_param.h`
ANR v1 ISP parameter layout. `struct sh_css_isp_anr_params` is just a single signed `threshold`. That small layout explains why the richer public config is mostly unused here. Study note: this is a good example of host API breadth exceeding actual kernel ABI.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_types.h`
Public ANR v1 config/type header. Defines `ANR_BPP`, `ANR_ELEMENT_BITS` using `round_up()`, and `struct ia_css_anr_config` with `threshold`, a `4*4*4` threshold table, and three factors. Integration is through `ia_css_isp_config.anr_config`. Risk is dead fields or future-use fields with no visible encode path in this subset.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2.host.c`
ANR v2 host encoder for threshold tables. `ia_css_anr2_vmem_encode()` copies flat `ia_css_anr_thres.data[]` into a 2D VMEM vectorized layout using `ANR_PARAM_SIZE` and `ISP_VEC_NELEMS`; debug trace is a stub. Integration is via generated `ia_css_process_anr2()` into `IA_CSS_ISP_VMEM`. Risk is hard dependence on vector dimensions matching the VMEM macro layout.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2.host.h`
ANR v2 host declarations. Pulls in `sh_css_params.h`, public types, param layout, and the default threshold-table declaration header. Exposes encode/debug functions only. Dependency-heavy because vector constants come from broader ISP parameter infrastructure.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_param.h`
ANR v2 ISP VMEM parameter layout. `struct ia_css_isp_anr2_params` is a `VMEM_ARRAY(data, ANR_PARAM_SIZE * ISP_VEC_NELEMS)`, matching the encoder’s flattened-to-vectorized copy. This is a direct ABI contract with ISP VMEM layout. Any change to `ANR_PARAM_SIZE` or vector width is breaking.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_table.host.c`
Default data table for ANR v2 thresholds. `default_anr_thres` is a large static initializer under `#if 1`, with a zeroed alternative disabled by preprocessor. Its only role is to seed host configs. Study note: because the table is opaque and large, verification usually means tracing where it is installed, not reading values manually.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_table.host.h`
Tiny declaration header for `default_anr_thres`. It isolates the huge table definition from users. Integration is by default-config setup or callers that want ANR2 thresholds. No logic.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_types.h`
Public ANR v2 threshold type. Defines `ANR_PARAM_SIZE 13` and `struct ia_css_anr_thres { s16 data[13 * 64]; }`. This is the public flat representation later reshaped for VMEM. Risk is baked-in table size assumptions across host and firmware.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh.host.c`
Brightness histogram/3A support host code. `ia_css_bh_encode()` converts AE Y coefficients from public 3A config into fixed-point ISP params using `uDIGIT_FITTING`, while `ia_css_bh_hmem_decode()` deinterleaves hardware histogram memory into RGBy outputs. Generated param code also marks HMEM0 dirty when present. Risks: dependence on HMEM size/layout macros and fixed-point conversion correctness.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh.host.h`
BH host declarations. It exposes HMEM decode and DMEM encode helpers, depending on BH parameter layout and S3A types. This is a bridge between 3A user config/statistics and BH-specific ISP representation. Straightforward integration header.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_param.h`
BH parameter-layout header. `sh_css_isp_bh_params` contains Y coefficients for histogram generation; `sh_css_isp_bh_hmem_params` models histogram storage with `[ISP_HIST_COMPONENTS][IA_CSS_HMEM_BH_UNIT_SIZE]`. It conditionally pulls in `hmem.h` outside pipe generation. Risk is that the comment notes the HMEM type is a workaround, so tooling and C layout may diverge if changed casually.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_types.h`
BH public table/type definitions. It derives table sizes from histogram macros and defines color-plane indices (`R/G/B/Y`) plus `struct ia_css_bh_table`. Used by decode code and 3A consumers. Key study note: table sizing is intentionally tied to HMEM constants, not standalone.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.c`
BNLM host encoder, more algorithmic than most kernel glue. `bnlm_lut_encode()` validates/normalizes small threshold/value LUTs into vectorized VMEM blocks replicated across the ISP vector width; `ia_css_bnlm_vmem_encode()` builds all VMEM lookup structures plus helper arrays like `div_lut_intercepts` and `power_of_2`; `ia_css_bnlm_encode()` fills DMEM scalars; debug tracing prints scalar knobs. Risks: assertion-only validation, implicit LUT size expectations (`2..16`), and baked approximation tables (`div_lut_*`) that are easy to break numerically.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.h`
BNLM host declarations. Exposes VMEM encoder, DMEM encoder, and optional debug trace, pulling in the public config and param-layout types. Integration is with any kernel using Bayer Non-Linear Mean denoising, though this subset does not show the generated caller. Important because both memory classes are programmed separately.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_param.h`
BNLM ISP parameter layout. Defines reusable `bnlm_lut`, large `bnlm_vmem_params` containing many LUTs/vector arrays, and `bnlm_dmem_params` for scalar runtime knobs. This is the concrete target of the host encoders and therefore the firmware ABI for BNLM. Risk is structural complexity and dependence on `ISP_VEC_NELEMS`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_types.h`
Public BNLM configuration surface. `struct ia_css_bnlm_config` exposes radial dependency toggles, exponential approximation coefficients, detail thresholds, match-quality indices, and many 15-threshold/16-value LUT pairs for different sub-functions. Integration is purely through the BNLM encoders. Study note: this config is expressive but easy to misuse because constraints are mostly enforced by assertions, not types.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2.host.c`
Host defaults and encoder for Bayer Noise Reduction 2.2. `default_bnr2_2_config` seeds many gain/threshold/detail parameters, and `ia_css_bnr2_2_encode()` performs a field-for-field copy into `sh_css_isp_bnr2_2_params`; debug tracing dumps every knob when enabled. This is a clean example of a public config matching ISP layout closely. Risk is mostly numerical tuning quality rather than marshaling complexity.
