## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_msgs.h`
- Purpose: protocol header for firmware-to-host HFI message IDs and wire-format packet structs used by the Venus core and session message parser.
- Important symbols: `HFI_MSG_*` constants split into system/session/event classes; picture type flags like `HFI_PICTURE_I/P/B/IDR`; many packet layouts with flexible-array tails such as `hfi_msg_event_notify_pkt`, `hfi_msg_session_fbd_compressed_pkt`, `hfi_msg_session_property_info_pkt`.
- Dependencies: relies on `struct hfi_pkt_hdr`, `struct hfi_session_hdr_pkt`, `u32/u8`, and `struct venus_core` defined elsewhere; packet layout correctness is ABI-critical.
- Integration role: consumed by interrupt/message handling in `hfi_venus.c` and by `hfi_process_msg_packet()` implementations; function declarations expose the top-level message processing entry points.
- Risks and study notes: many packets contain variable payloads (`data[]`, `msg_data[]`, `buffer_info[]`), so callers must trust size fields from firmware; field ordering and exact widths are hardware ABI, so any change is compatibility-sensitive.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_parser.c`
- Purpose: parses capability/property blobs returned by firmware into `venus_core->caps`, codec masks, format tables, profile/level tables, and max-session limits.
- Important symbols: `init_codecs()`, `for_each_codec()`, `parse_codecs()`, `parse_caps()`, `parse_profile_level()`, `parse_raw_formats()`, `hfi_platform_parser()`, and exported `hfi_parser()`.
- Dependencies: uses `core.h`, `hfi_helper.h`, `hfi_parser.h`, platform callbacks from `hfi_platform_get()`/`hfi_platform_get_codecs()`, and many HFI property structs/constants from other headers.
- Integration role: bridges raw firmware property frames to the driver’s normalized capability model; for v1xx it accumulates per-session capability discovery and marks matching `hfi_plat_caps.valid` in `parser_fini()`, while later versions can fall back to static platform capability tables.
- Risks and study notes: size accounting is subtle and inconsistent across property types (`parse_caps()` returns `sizeof(*caps)` despite variable-length payload, `parse_alloc_mode()` returns only `sizeof(*mode)`), so malformed or version-skewed firmware blobs could desynchronize the parser; bounds checks exist but several paths rely on implicit struct packing and word alignment.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_parser.h`
- Purpose: declares `hfi_parser()` and provides inline helpers for querying parsed capability ranges from a `venus_inst`.
- Important symbols: `get_cap()`, `cap_min/max/step()`, and convenience wrappers like `frame_width_min()`, `frame_height_max()`, `frate_*()`, `core_num_max()`, `mbs_per_frame_max()`.
- Dependencies: depends on `core.h` and `venus_caps_by_codec()` returning the relevant `hfi_plat_caps`.
- Integration role: central read API used by higher layers such as decoder setup and PM/load code to constrain formats and compute resource requirements.
- Risks and study notes: missing capability entries silently return `0`, so callers must distinguish “unsupported/missing” from valid zero-valued caps; this makes defensive call-site validation important.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_plat_bufs.h`
- Purpose: declares the v6 buffer-requirement parameter struct and the platform-specific buffer requirement calculator.
- Important symbols: `struct hfi_plat_buffers_params` carries geometry, codec, color formats, HFI version, VPP pipe count, and a session-type-specific union for decode/encode knobs; `hfi_plat_bufreq_v6()` is the exported calculator.
- Dependencies: uses `linux/types.h`, `hfi_helper.h`, `enum hfi_version`, and `struct hfi_buffer_requirements`.
- Integration role: provides the typed input contract for `hfi_platform` buffer sizing on newer hardware.
- Risks and study notes: the union means callers must populate fields consistent with `session_type`; wrong branch population can yield nonsensical sizes with no local validation.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_plat_bufs_v6.c`
- Purpose: implements detailed buffer-size formulas for v6-class decode/encode paths, including input/output sizes and multiple internal scratch/persist allocations.
- Important symbols: large macro set for line-buffer and metadata sizing; codec-specific helpers like `h264d_scratch_size()`, `hfi_iris2_h265d_non_comv_size()`, `calculate_enc_output_frame_size()`, `enc_scratch2_size()`; dispatch tables `dec_bufsize_ops` and `enc_bufsize_ops`; public `hfi_plat_bufreq_v6()`.
- Dependencies: uses `hfi.h`, `hfi_plat_bufs.h`, `helpers.h`, V4L2 pixel format constants, HFI buffer-type/version macros, and `venus_helper_get_framesz_raw()`.
- Integration role: platform `bufreq` backend for `hfi_plat_v6`, translating codec/session/runtime parameters into firmware buffer requirements used by decoder/encoder configuration.
- Risks and study notes: formulas are hardware-tuned and opaque, with heavy integer arithmetic and alignment dependencies; overflow risk is mostly mitigated by `u32` conventions but large 8K paths still deserve scrutiny. Behavior also depends on correct selection of UBWC/10-bit formats, split-mode, and pipe counts.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform.c`
- Purpose: common dispatcher for version-specific HFI platform data and helper wrappers for codec frequency and codec-mask queries.
- Important symbols: `hfi_platform_get()`, `hfi_platform_get_codec_vpp_freq()`, `hfi_platform_get_codec_vsp_freq()`, `hfi_platform_get_codec_lp_freq()`, `hfi_platform_get_codecs()`.
- Dependencies: depends on `hfi_plat_v4` and `hfi_plat_v6`, `core.h`, and version/core-identification macros like `IS_IRIS2_1`.
- Integration role: isolates the rest of the driver from direct knowledge of which platform table applies to a given HFI version.
- Risks and study notes: `hfi_platform_get_codec_vsp_freq()` mistakenly gates on `plat->codec_vpp_freq` before calling `codec_vsp_freq`; harmless if both are always populated, but it is a visible coupling bug. `hfi_platform_get_codecs()` applies an extra Iris2.1 VP8 mask after the platform callback.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform.h`
- Purpose: shared type definitions for platform capability tables, codec frequency tables, and the `hfi_platform` virtual-function interface.
- Important symbols: limits such as `MAX_FMT_ENTRIES`, `MAX_CAP_ENTRIES`, `MAX_CODEC_NUM`, `MAX_SESSIONS`; `struct raw_formats`, `struct hfi_plat_caps`, `struct hfi_platform_codec_freq_data`, `struct hfi_platform`.
- Dependencies: includes `hfi.h`, `hfi_plat_bufs.h`, `hfi_helper.h`, and V4L2 type definitions.
- Integration role: defines the schema used by both static capability tables (`hfi_platform_v4.c`, `hfi_platform_v6.c`) and runtime parsers/query helpers.
- Risks and study notes: fixed-size arrays cap how much firmware capability data can be represented; `hfi_plat_caps.valid` is documented as v1xx-only state, so readers should not assume it matters on later platforms.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform_v4.c`
- Purpose: supplies static v4 platform capability tables and codec frequency data, with a separate reduced `caps_lite` profile for lite hardware.
- Important symbols: `caps[]`, `caps_lite[]`, `get_capabilities()`, `get_codecs()`, `codec_freq_data[]`, `codec_freq_data_lite[]`, and final `hfi_plat_v4`.
- Dependencies: uses `core.h`, `hfi_platform.h`, `is_lite(core)`, HFI capability/profile/color-format constants, and V4L2 pixel format IDs.
- Integration role: fallback/static capability source for v4 hardware and the source of VPP/VSP/low-power frequency coefficients used by PM/load scaling.
- Risks and study notes: tables are hand-authored policy, not parsed from firmware, so stale caps/frequency entries can diverge from actual silicon or firmware revisions. `get_codecs()` derives masks by iterating the capability table rather than maintaining a separate source of truth.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform_v6.c`
- Purpose: supplies static v6 platform capabilities, codec frequency data, and the v6 buffer-requirement hook.
- Important symbols: `caps[]`, `get_capabilities()`, `get_codecs()`, `codec_freq_data[]`, `get_codec_freq_data()`, and exported `hfi_plat_v6` with `.bufreq = hfi_plat_bufreq_v6`.
- Dependencies: same general HFI/V4L2/core dependencies as v4, plus the v6 buffer backend.
- Integration role: platform description for 6xx-class hardware, including higher 8K-oriented caps and per-codec clock coefficients.
- Risks and study notes: lite v6 returns `NULL` capabilities and early-outs codec queries, so callers must handle missing platform caps gracefully; hardcoded `*count = 8` in `get_codecs()` assumes the table shape rather than deriving it.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus.c`
- Purpose: core HFI transport implementation for queue setup, DMA-backed shared memory, firmware boot/shutdown, command submission, interrupt handling, and session/core operations exposed through `struct hfi_ops`.
- Important symbols: queue metadata structs, `venus_hfi_device`, queue helpers `venus_write_queue()`/`venus_read_queue()`, power/boot helpers `venus_run()`, `venus_power_on/off()`, ISR pair `venus_isr()`/`venus_isr_thread()`, session command wrappers, suspend/resume logic, and exported `venus_hfi_create()/destroy()/queues_reinit()`.
- Dependencies: heavy interaction with `core.h`, HFI command/message helpers, register definitions from `hfi_venus_io.h`, firmware/resource tables, DMA API, IRQ/threading primitives, completions, and many platform-version macros.
- Integration role: this is the transport spine between Linux and the Venus firmware. Higher layers build packets via helper functions, this file places them on shared queues, wakes hardware, drains responses, completes synchronous flows, and coordinates firmware power collapse.
- Risks and study notes: correctness depends on ring-buffer arithmetic, packet-size trust, and memory barriers (`rmb/wmb/mb`) around shared-memory queue state. There are many version-specific branches for V1/V4/V6/Iris variants, so regressions often hide in hardware-specific suspend/interrupt paths. `venus_read_queue()` drops oversized/bad packets by jumping read index to writer, which is robust against lockup but can hide root-cause firmware corruption.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus.h`
- Purpose: minimal public header for HFI transport lifecycle helpers.
- Important symbols: `venus_hfi_create()`, `venus_hfi_destroy()`, `venus_hfi_queues_reinit()`.
- Dependencies: only forward-declares `struct venus_core`.
- Integration role: lets core bring up or tear down the Venus HFI backend without exposing internal transport state.
- Risks and study notes: intentionally thin; behavior is defined entirely in `hfi_venus.c`.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus_io.h`
- Purpose: register map and bit definitions for Venus VBIF/CPU/wrapper/TZ/AON blocks across hardware generations.
- Important symbols: base addresses (`VBIF_BASE`, `CPU_CS_BASE[_V6]`, `WRAPPER_BASE[_V6]`, `WRAPPER_TZ_BASE_V6`, `AON_BASE_V6`), interrupt bits, power-status/control registers, AXI halt controls, queue-table registers, and timeout constants.
- Dependencies: expects `BIT()` and standard integer macros from kernel headers included by consumers.
- Integration role: shared hardware ABI for low-level bring-up, interrupt acknowledge, idle detection, reset/power sequencing, and suspend in `hfi_venus.c` and PM code.
- Risks and study notes: register naming is version-multiplexed in one file; callers must select the right branch by hardware macro. Typos are ABI bugs, and some names reflect legacy quirks (`WRAPPER_INTR_MASK_A2HWD_BASK`).

## `sources/bpf-next/drivers/media/platform/qcom/venus/pm_helpers.c`
- Purpose: power-management and performance-scaling layer for Venus core/vcodec clocks, PM domains, resets, bandwidth voting, and dynamic core assignment.
- Important symbols: clock helpers (`core_clks_*`, `vcodec_clks_*`), load computation (`load_per_instance()`, `load_scale_v1()`, `load_scale_v4()`), bandwidth mapping (`mbs_to_bw()`, `load_scale_bw()`), v4/v6 multi-core logic (`decide_core()`, `acquire_core()`, `release_core()`), and versioned `venus_pm_ops` tables.
- Dependencies: broad kernel PM/clock/icc/reset/OPP APIs, `core.h`, `hfi_parser.h` capability helpers, `hfi_platform.h` frequencies, `hfi_venus_io.h` power-control registers, and session property setters via `hfi_session_set_property()`.
- Integration role: abstracts per-generation power sequencing and scaling so decoder/encoder/core code can request PM actions through `venus_pm_ops`; also decides encoder low-power mode and video-core placement on newer hardware.
- Risks and study notes: the load-to-bandwidth lookup loop in `mbs_to_bw()` is non-obvious and should be checked against table sort order assumptions. `legacy_binding` is global static state, so behavior is process-wide per module, not per-core. Core-assignment logic mixes throughput, per-core frequency coefficients, and low-power mode transitions, making it a high-regression area.

## `sources/bpf-next/drivers/media/platform/qcom/venus/pm_helpers.h`
- Purpose: declares the PM ops vtable and small wrappers used by the rest of the driver.
- Important symbols: `struct venus_pm_ops`, `venus_pm_get()`, and inline helpers `venus_pm_load_scale()`, `venus_pm_acquire_core()`, `venus_pm_release_core()`.
- Dependencies: depends on `struct venus_core`, `struct venus_inst`, and `enum hfi_version`.
- Integration role: lightweight interface layer between codec/core code and the PM backend chosen by HFI version.
- Risks and study notes: wrappers silently no-op if an op pointer is absent, so unsupported functionality can degrade quietly.

## `sources/bpf-next/drivers/media/platform/qcom/venus/vdec.c`
- Purpose: V4L2 mem2mem decoder implementation for Venus, covering format negotiation, queue setup, stream start/stop, event handling, session lifecycle, runtime PM, and platform-device registration.
- Important symbols: decoder format table `vdec_formats[]`; format helpers `find_format*()` and `vdec_try_fmt_common()`; queue ops `vdec_queue_setup()`, `vdec_start_streaming()`, `vdec_stop_streaming()`; session/configuration helpers `vdec_output_conf()`, `vdec_session_init()`, `vdec_session_release()`; HFI callbacks `vdec_buf_done()`, `vdec_event_notify()`; probe/open/close functions and `vdec_ioctl_ops`.
- Dependencies: V4L2/vb2/m2m frameworks, `core.h`, `helpers.h`, HFI parser capability helpers, PM helpers, HFI session APIs, firmware revision helpers, and many state/flag fields in `venus_inst`.
- Integration role: user-facing decoder node. It translates V4L2 ioctls and VB2 streaming into HFI session/property/buffer operations, handles dynamic resolution change, drain/EOS, DPB setup, and runtime power/core acquisition.
- Risks and study notes: state machine complexity is high (`VENUS_DEC_STATE_*`, `reconfig`, `drain_active`, `next_buf_last`, `streamon_*`), especially around DRC and stop/start. There is a firmware-specific EOS-address quirk gated only for `IS_IRIS2` and firmware `<= 1.0.87`. Many validations depend on helper-returned buffer requirements matching locally computed frame sizes.

## `sources/bpf-next/drivers/media/platform/qcom/venus/vdec.h`
- Purpose: tiny decoder header exposing control initialization.
- Important symbols: `vdec_ctrl_init(struct venus_inst *inst)`.
- Dependencies: forward-declares `struct venus_inst`.
- Integration role: lets `vdec.c` initialize per-instance V4L2 decoder controls from `vdec_ctrls.c`.
- Risks and study notes: no standalone logic here.

## `sources/bpf-next/drivers/media/platform/qcom/venus/vdec_ctrls.c`
- Purpose: defines V4L2 decoder controls, their setters/getters, and control-handler initialization for a decoder instance.
- Important symbols: `vdec_op_s_ctrl()`, `vdec_op_g_volatile_ctrl()`, `vdec_ctrl_ops`, `vdec_ctrl_init()`.
- Dependencies: V4L2 controls API, `core.h`, `helpers.h`, and helper queries like `venus_helper_get_profile_level()` / `venus_helper_get_bufreq()`.
- Integration role: maps userspace control IDs to `inst->controls.dec` fields and exposes volatile firmware-derived values such as active profile/level and minimum capture buffers.
- Risks and study notes: only a subset of controls is wired through to firmware later in `vdec_set_properties()`, so some controls are stored state until session setup. `V4L2_CID_MPEG_VIDEO_DEC_CONCEAL_COLOR` uses a 64-bit control and later gets bit-packed in `vdec.c`, so endianness/packing assumptions matter.
