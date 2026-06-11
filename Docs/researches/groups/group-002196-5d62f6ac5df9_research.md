## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen1.c`
Purpose: Gen1 VFE streaming/runtime logic for older Qualcomm CAMSS VFEs. It owns enable/disable, buffer programming, framedrop control, and ISR-side state transitions for PIX and RDI outputs.

Important symbols/configuration:
- `VFE_FRAME_DROP_UPDATES` and `VFE_NEXT_SOF_MS` shape framedrop register sequencing and disable-time waits.
- `vfe_gen1_enable()`, `vfe_gen1_disable()`, `vfe_gen1_halt()` are the public control points.
- `vfe_enable_output()` and `vfe_disable_output()` implement the hardware sequence around `wm_enable`, `reg_update`, CAMIF/xbar/module config, and IRQ enablement.
- Buffer/state helpers (`vfe_output_init_addrs`, `vfe_output_frame_drop`, `vfe_buf_update_wm_on_*`) encode the Gen1 ping/pong DMA model and `VFE_OUTPUT_*` state machine.
- ISR handlers (`vfe_isr_sof`, `vfe_isr_reg_update`, `vfe_isr_wm_done`, `vfe_isr_halt_ack`) complete waiters and recycle buffers.
- `vfe_word_per_line()` only handles a small set of YUV/NV formats.

Dependencies:
- Heavy use of `struct vfe_hw_ops_gen1` via `vfe->ops_gen1`, plus generic `vfe->res->hw_ops->reg_update*`.
- Uses vb2 completion APIs, `camss_find_sensor_pad()`, `v4l2_subdev_call(... g_skip_frames ...)`, and shared queue helpers from `camss-vfe.c`.

Integration role:
- This is the Gen1 implementation plugged into generic VFE plumbing through `vfe_isr_ops_gen1` and `vfe_video_ops_gen1`.
- It bridges V4L2 buffer flow to Gen1-specific WM/CAMIF hardware programming.

Risks:
- State machine is delicate: `VFE_OUTPUT_SINGLE/CONTINUOUS/STOPPING/IDLE` transitions depend on ISR ordering and pending-buffer availability.
- Disable path waits for SOF and reg-update with timeouts but continues after logging, so partial shutdown may still proceed.
- `vfe_isr_wm_done()` contains `if (output->gen1.active_buf == active_index && 0)`, effectively disabling a mismatch check; this looks like intentionally dead validation.
- `vfe_word_per_line()` silently returns 0 for unsupported formats.

Study notes:
- Read enable/disable flow together with ISR callbacks; Gen1 correctness depends on completion handshakes.
- PIX and non-PIX paths diverge significantly: PIX configures module/camif/demux/scale/crop/clamp/xbar, RDI configures one WM directly.
- Framedrop programming is used not just for frame skipping from sensors but also as part of buffer availability control.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen1.h`
Purpose: Gen1 VFE interface contract and a few shared helpers/prototypes.

Important symbols/configuration:
- `struct vfe_hw_ops_gen1` defines the Gen1-specific register/programming surface: WM routing, CAMIF control, IRQ setup, QoS/DS, framedrop, ping/pong addresses, UB allocation, and halt handling.
- `vfe_calc_interp_reso()` is a small inline scaler helper returning interpolation mode buckets based on `input/output`.
- Declares `vfe_gen1_enable`, `vfe_gen1_disable`, `vfe_gen1_halt`, `vfe_word_per_line`, `vfe_isr_ops_gen1`, and `vfe_video_ops_gen1`.

Dependencies:
- Depends on generic `camss-vfe.h` types such as `struct vfe_device`, `struct vfe_line`, `struct vfe_output`, and `enum vfe_line_id`.

Integration role:
- Serves as the ABI between generic VFE code and per-SoC Gen1 register backends (`vfe_ops_4_1`, `vfe_ops_4_7`, etc. elsewhere).

Risks:
- The ops table is wide and imperative; missing or inconsistent backend implementations would break runtime sequencing subtly.
- Comments have a small typo: the halt prototype block says `vfe_gen1_enable - Halt VFE module`.

Study notes:
- Use this file as the map for what Gen1 backends must implement before reading a specific `vfe_ops_*` backend.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen3.c`
Purpose: Minimal Gen3 VFE backend for newer Qualcomm CAMSS generations, mostly for RDI-style write-master setup and generic integration.

Important symbols/configuration:
- `IS_VFE_690`, `BUS_REG_BASE_*`, `RDI_WM_*` encode register layout differences for `CAMSS_8775P`/`CAMSS_8300` versus “780” layout and lite/full VFE variants.
- Register macros define the Gen3 bus WM programming model, especially image address, frame increment, default width/stride, framedrop, IRQ subsample, and MMU prefetch.
- `vfe_wm_start()`, `vfe_wm_stop()`, `vfe_wm_update()` are the concrete DMA programming hooks.
- `vfe_reg_update()` delegates to `camss_reg_update()` using `line_id` as `port_id`.
- `vfe_video_ops_gen3` uses generic `vfe_queue_buffer_v2` / `vfe_flush_buffers`.
- `vfe_ops_gen3` binds these hooks into the generic `struct vfe_hw_ops`.

Dependencies:
- Depends on generic Gen2/Gen3 buffer flow in `camss-vfe.c`, plus external CSID register-update plumbing via `camss_reg_update`.
- Uses `vfe_is_lite()` from generic VFE code.

Integration role:
- Supplies the hardware-specific half of the generic v2 buffer model (`vfe_enable_v2`, `vfe_buf_done`, etc.).
- Newer SoC resource tables in `camss.c` select this backend.

Risks:
- ISR and halt are effectively stubs: `vfe_isr()` returns handled without reading hardware, and `vfe_halt()` relies on disable/reset elsewhere.
- Address programming differs by generation (`addr` vs `addr >> 8`); wrong SoC classification would corrupt DMA addresses.
- `vfe_global_reset()` just completes reset via `vfe_isr_reset_ack()` rather than driving hardware.

Study notes:
- This file is intentionally thin; most streaming state is centralized in generic `camss-vfe.c`.
- Compare with Gen1 file to see the architectural shift from ping/pong/stateful WM logic to a simpler “queue/update/reset” model.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-vbif.c`
Purpose: Tiny VBIF helper that writes fixed register settings for VFE VBIF blocks.

Important symbols/configuration:
- `VBIF_FIXED_SORT_EN` and `VBIF_FIXED_SORT_SEL0` are the only visible programmed registers.
- `vfe_vbif_write_reg()` wraps `writel_relaxed()` against `vfe->vbif_base`.
- `vfe_vbif_apply_settings()` writes fixed values `0xfff` and `0x555000`.

Dependencies:
- Requires `vfe->vbif_base` to be mapped by generic VFE init.

Integration role:
- Backend utility for SoCs that advertise `has_vbif` in VFE resources.

Risks:
- Hard-coded magic values with no local documentation; portability depends on correct SoC/resource pairing.
- No readback or error detection.

Study notes:
- This is configuration-only, not a state machine. Look for callers elsewhere to understand when VBIF tuning is applied.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-vbif.h`
Purpose: Public declarations for VBIF register access and VBIF preset application.

Important symbols/configuration:
- Exposes `vfe_vbif_write_reg()` and `vfe_vbif_apply_settings()`.

Dependencies:
- Pulls in `camss-vfe.h` for `struct vfe_device`.

Integration role:
- Lightweight header used by any VFE backend or init path that needs VBIF tuning.

Risks:
- No symbolic register definitions are exported here; consumers rely on the `.c` implementation only.

Study notes:
- Header is purely declarative; behavior is entirely in `camss-vfe-vbif.c`.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe.c`
Purpose: Generic VFE core shared across generations. It defines format tables, V4L2 subdevice behavior, power/clock management, buffer queue helpers, output reservation, registration, and parts of Gen2/Gen3 streaming.

Important symbols/configuration:
- Large static format tables (`formats_rdi_*`, `formats_pix_*`) define media-bus to V4L2 pixel format capability per hardware family.
- `vfe_src_pad_code()` maps sink media-bus codes to allowed source codes, with SoC-version-specific conversions.
- Generic v2 path: `vfe_enable_v2()`, `vfe_enable_output_v2()`, `vfe_get_output_v2()`, `vfe_queue_buffer_v2()`, `vfe_buf_done()`, `vfe_disable()`, `vfe_disable_output()`.
- Power/reset flow: `vfe_get()`, `vfe_put()`, `vfe_reset()`, `vfe_pm_domain_on/off()`, `vfe_set_clock_rates()`, `vfe_check_clock_rates()`.
- Buffer/WM bookkeeping: `vfe_reserve_wm()`, `vfe_release_wm()`, `vfe_put_output()`, `vfe_buf_get_pending()`, `vfe_buf_add_pending()`, `vfe_flush_buffers()`.
- V4L2 subdev pad ops implement format, compose, and crop negotiation for PIX lines.
- Entity registration: `msm_vfe_subdev_init()`, `msm_vfe_register_entities()`, `msm_vfe_unregister_entities()`.

Dependencies:
- Depends on Linux media/V4L2/vb2 infrastructure, shared CAMSS helpers from `camss.c`, and per-generation hardware ops from `struct vfe_hw_ops`.
- Uses sensor controls through `camss_get_pixel_clock()` and `camss_find_sensor_pad()`.

Integration role:
- This is the center of VFE lifecycle management. Per-SoC resources in `camss.c` choose a backend ops table, while this file handles the common device/subdev/video node model.

Risks:
- Many paths combine locks, completions, runtime PM, and media graph state; sequencing bugs would be hard to diagnose.
- `vfe_get_output_v2()` comments explicitly note the 1:1 line-to-WM mapping does not work for PIX streams.
- Clock rate computation depends on external sensor pixel-rate controls and format bpp lookup; missing controls fall back to highest clock.
- `vfe_flush_buffers()` completes active buffers without nulling `buf[0]/buf[1]`, so callers must not assume ownership is cleared here.
- Source format propagation and crop/compose math are version- and line-specific; off-by-one/alignment regressions are plausible.

Study notes:
- Separate concerns when reading: format negotiation, power/clocking, output/buffer lifecycle, and registration.
- The file contains both legacy/Gen1-adjacent generic helpers and newer v2 buffer flow used by Gen3 backends.
- `vfe_bpl_align()` is important for userspace-visible buffer layout.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe.h`
Purpose: Core VFE data model and public API for CAMSS VFE modules.

Important symbols/configuration:
- Pad IDs and counts: `MSM_VFE_PAD_SINK`, `MSM_VFE_PAD_SRC`, `MSM_VFE_PADS_NUM`.
- Timeouts/constants: `VFE_HALT_TIMEOUT_MS`, `VFE_FRAME_DROP_VAL`, `MSM_VFE_IMAGE_MASTERS_NUM`.
- `enum vfe_output_state` and `enum vfe_line_id` define the main state and topology vocabulary.
- `struct vfe_output` stores WM allocation, active buffers, pending list, generation-specific runtime fields (`gen1.active_buf/wait_sof`, `gen2.active_num`), completions, and sequence counters.
- `struct vfe_line` ties one V4L2 subdev line to pads, formats, crop/compose, a `camss_video`, and a `vfe_output`.
- `struct vfe_hw_ops` is the generic backend ABI; `struct vfe_isr_ops` is the logical ISR callback set.
- `struct vfe_subdev_resources` describes SoC resource properties including lite/VBIF/power-domain flags and format tables.
- `struct vfe_device` is the runtime object tying clocks, MMIO, lines, completions, locks, mappings, ops, and power state together.

Dependencies:
- Includes `camss-video.h` and `camss-vfe-gen1.h`, so it is the crossroad between video-node plumbing and Gen1 specifics.

Integration role:
- Shared contract used by `camss.c`, `camss-vfe.c`, Gen1/Gen3 implementations, and per-SoC register backends.

Risks:
- `vfe_output` uses a generation-tagged union without explicit runtime tagging beyond backend selection; misuse across generations would corrupt semantics.
- `wm_idx[3]` assumes at most three WMs per output.

Study notes:
- This header is the best entry point for understanding the driver’s layering and state ownership before reading implementation files.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-video.c`
Purpose: Generic V4L2 video-node implementation for CAMSS capture outputs. It translates subdev formats into vb2 queue behavior and manages media-pipeline streaming from userspace.

Important symbols/configuration:
- `video_mbus_to_pix_mp()` computes bytes-per-line and sizeimage from `camss_format_info` and alignment.
- `video_remote_subdev()` / `video_get_subdev_format()` pull active format from the upstream subdev graph.
- vb2 ops: `video_queue_setup`, `video_buf_init`, `video_buf_prepare`, `video_buf_queue`, `video_prepare_streaming`, `video_start_streaming`, `video_stop_streaming`, `video_unprepare_streaming`.
- Userspace ioctls: format enumeration, frame-size enumeration, get/set/try format, input selection.
- `__video_try_fmt()` is the format normalization core, including special handling for `line_based` outputs.
- Registration helpers: `msm_video_register()`, `msm_video_unregister()`, `msm_video_release()`.

Dependencies:
- Uses vb2 DMA-SG memory, media-controller graph traversal, V4L2 subdev streaming calls, and `camss_video_ops` callbacks supplied by VFE code.
- Relies on `camss_format_info` tables and `camss-video.h` structures.

Integration role:
- This is the userspace-facing buffer node layer; VFE subdevices expose topology, and this file turns that into capture device nodes.

Risks:
- `video_start_streaming()` walks upstream entities and starts them in order, but stop errors in `video_stop_streaming()` return early after logging, potentially leaving some entities streaming.
- `video_buf_init()` derives chroma plane DMA address for NV12/NV21/NV16/NV61 by arithmetic on plane 0; this assumes contiguous layout matching `sizeimage`.
- Format validation is strict in `video_check_format()` and will reject mismatches between cached video-node format and current upstream subdev format.

Study notes:
- Follow one buffer through `video_buf_queue()` into VFE queueing logic, then back via `vb2_buffer_done()` in VFE ISR paths.
- `line_based` behavior matters for PIX-style outputs where userspace may request custom `bytesperline/sizeimage`.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-video.h`
Purpose: Shared video-node data structures and operation hooks for CAMSS capture devices.

Important symbols/configuration:
- `struct camss_buffer` extends `vb2_v4l2_buffer` with up to three DMA addresses and queue linkage.
- `struct camss_video_ops` defines the minimal backend contract: `queue_buffer` and `flush_buffers`.
- `struct camss_video` stores the vb2 queue, `video_device`, media pad, active V4L2 format, ops, locks, alignment policy, `line_based` flag, and format table.

Dependencies:
- Depends on V4L2/vb2 headers and `struct camss_format_info` indirectly.

Integration role:
- Used by VFE lines to expose capture nodes and by `camss-video.c` to drive buffer lifecycle.

Risks:
- The interface is intentionally small; backend bugs in queue/flush semantics are not insulated here.
- `addr[3]` limits supported plane count to three.

Study notes:
- This header is a compact summary of the userspace-visible video-node abstraction inside CAMSS.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss.c`
Purpose: CAMSS top-level driver. It declares SoC resource tables, probes the platform device, initializes subdevices, links the media graph, manages async sensor binding, runtime PM/interconnects, and exposes shared helper functions.

Important symbols/configuration:
- Massive static `camss_subdev_resources` tables encode per-SoC clocks, rates, MMIO names, IRQ names, power-domain flags, VFE/CSID backends, format sets, and ICC bandwidth presets.
- `camss_add_clock_margin()`, `camss_enable_clocks()`, `camss_disable_clocks()` are shared infra helpers.
- Media-graph helpers: `camss_find_sensor_pad()`, `camss_get_link_freq()`, `camss_get_pixel_clock()`.
- Parent device mediation for CSID/VFE coupling: `camss_pm_domain_on/off()`, `vfe_parent_dev_ops_*`.
- Endpoint parsing and notifier: `camss_parse_endpoint_node()`, `camss_parse_ports()`, async notifier callbacks.
- Core lifecycle: `camss_init_subdevices()`, `camss_register_entities()`, `camss_link_entities()`, `camss_probe()`, `camss_remove()`.
- Runtime PM bandwidth programming: `camss_runtime_suspend()` / `camss_runtime_resume()`.
- Dispatch shims: `camss_reg_update()` routes to CSID; `camss_buf_done()` routes to VFE.

Dependencies:
- Pulls together all CAMSS modules: CSIPHY, CSID, ISPIF, VFE, media/V4L2, interconnect, PM domains, and DT graph parsing.

Integration role:
- This is the platform glue and configuration source of truth. VFE resource entries here select `vfe_ops_4_1`, `vfe_ops_170`, `vfe_ops_gen3`, format tables, line counts, lite/full variants, VBIF presence, and clock constraints.

Risks:
- Resource tables are large and hand-maintained; mismatched `reg` names, IRQ names, or clock arrays would fail probe or misprogram hardware.
- `camss_reg_update()` assumes `hw_id` indexes both CSID and VFE spaces meaningfully; newer Gen3 VFE code depends on that routing.
- Graph linking is broad: many all-to-all pad links are created, so correctness relies on later link enablement and format negotiation.
- Power-domain handling mixes legacy index-based attachment and name-based attachment, with fallback semantics that depend on DT shape.

Study notes:
- For subset A, this file is the architectural map: start from `*_resources` for a target SoC, then read the selected VFE backend.
- The visible split is clear: `camss.c` owns topology/resources, VFE code owns capture/runtime behavior.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss.h`
Purpose: Top-level CAMSS shared types, resource schemas, version enums, and helper prototypes.

Important symbols/configuration:
- `CAMSS_RES_MAX` and `CAMSS_INIT_BUF_COUNT` size several resource arrays and initial buffer programming behavior.
- `struct camss_subdev_resources` is the generic per-block resource schema used extensively in `camss.c`.
- `enum camss_version` enumerates supported SoC families and drives many version checks in VFE code.
- `struct camss_resources` aggregates all per-SoC tables and counts.
- `struct camss` is the driver root, holding media/V4L2 devices, subdevice arrays, wrapper MMIO, interconnect paths, and resource pointer.
- `struct camss_async_subdev` stores parsed sensor interface data from DT.
- `struct camss_clock` and `struct parent_dev_ops` define shared clock metadata and parent-child control hooks.

Dependencies:
- Includes all major subsystem headers: CSID, CSIPHY, ISPIF, VFE, format handling.

Integration role:
- Central schema header shared by the entire CAMSS driver stack.

Risks:
- Array limits are fixed compile-time constants; resource authors must stay within them.
- Function declarations include `camss_vfe_get/put`, but the visible implementation names are `vfe_parent_dev_ops_get/put` and `vfe_get/vfe_put`; users should verify call sites carefully.

Study notes:
- Read this header alongside `camss-vfe.h` to understand how CAMSS root state and per-VFE state fit together.

## `sources/bpf-next/drivers/media/platform/qcom/iris/Kconfig`
Purpose: Kconfig entry for the Qualcomm Iris V4L2 decoder driver.

Important symbols/configuration:
- Defines `CONFIG_VIDEO_QCOM_IRIS` as `tristate`.
- Depends on `VIDEO_DEV` and `ARCH_QCOM || COMPILE_TEST`.
- Selects `V4L2_MEM2MEM_DEV`, `QCOM_MDT_LOADER`, `QCOM_SCM`, and `VIDEOBUF2_DMA_CONTIG`.

Dependencies:
- The selected symbols show Iris depends on V4L2 mem2mem infrastructure, Qualcomm firmware loading, secure monitor calls, and contiguous vb2 DMA buffers.

Integration role:
- Build-time feature gate for the `qcom-iris` module.

Risks:
- `select` forces low-level dependencies on; integration issues can surface at link/runtime rather than config resolution if platform support is incomplete.

Study notes:
- This is decoder-focused despite the nearby CAMSS capture stack; it is a separate media driver path.

## `sources/bpf-next/drivers/media/platform/qcom/iris/Makefile`
Purpose: Build manifest for the `qcom-iris` driver objects.

Important symbols/configuration:
- `qcom-iris-objs` enumerates the compilation units contributing to `qcom-iris.o`.
- Gen1 platform support is conditional: `iris_platform_gen1.o` is included only when `CONFIG_VIDEO_QCOM_VENUS` is unset.
- `obj-$(CONFIG_VIDEO_QCOM_IRIS) += qcom-iris.o` ties object aggregation to the Kconfig symbol.

Dependencies:
- The source list shows subsystems for buffers, HFI protocol generations, platform generations, power/resources/state, vdec/venc, and VPU variants.

Integration role:
- Encodes the driver’s object graph and a noteworthy build-time relationship with the Venus driver config.

Risks:
- The conditional exclusion of `iris_platform_gen1.o` implies overlap or conflict with Venus support; build behavior changes based on unrelated media-driver configuration.
- Object ordering is conventional but large; missing files or wrong conditional logic would surface as unresolved symbols during link.

Study notes:
- Use this file as the entry map when navigating Iris implementation files; it exposes major architectural slices without needing source.
