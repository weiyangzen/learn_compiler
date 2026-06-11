## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_cmd.c`

Purpose: main command/control layer for the AtomISP PCI driver. It bridges V4L2/video buffer operations, sensor/subdev negotiation, CSS firmware APIs, interrupt/recovery handling, dynamic frequency scaling, and a large set of ISP parameter ioctls/config paths.

Important symbols/configuration:
- DFS and power/reset: `write_target_freq_to_hw()`, `atomisp_freq_scaling()`, `atomisp_reset()`. DFS depends on `isp->dfs`, `isp->hpll_freq`, PMC/IOSF registers such as `ISPSSPM1`, and `ATOMISP_DFS_MODE_*`.
- IRQ/event path: `atomisp_isr()`, `atomisp_isr_thread()`, `atomisp_msi_irq_init()/uninit()`, `atomisp_assert_recovery_work()`. Events are surfaced with `atomisp_sof_event()`, `atomisp_eof_event()`, `atomisp_3a_stats_ready_event()`, `atomisp_metadata_ready_event()`, `atomisp_reset_event()`.
- Buffer lifecycle: `atomisp_buf_done()`, `atomisp_buffer_done()`, `atomisp_flush_video_pipe()`, `atomisp_handle_parameter_and_buffer()`, `atomisp_recover_params_queue()`. Per-frame params are tracked by buffer index and matched using `frame_request_config_id[]` / `frame_params[]`.
- Format/setup path: `atomisp_try_fmt()`, `atomisp_set_fmt()`, `atomisp_set_fmt_to_snr()`, `atomisp_set_fmt_to_isp()`, `atomisp_get_padding()`, `atomisp_check_copy_mode()`, `atomisp_set_sensor_crop_and_fmt()`. This is the core sensor->CSI->ISP negotiation path.
- ISP parameter copy/apply path: `atomisp_cp_general_isp_parameters()`, `atomisp_cp_lsc_table()`, `atomisp_cp_morph_table()`, `atomisp_css_cp_dvs2_coefs()`, `atomisp_cp_dvs_6axis_config()`, `atomisp_apply_css_parameters()`, `atomisp_set_parameters()`.
- Feature controls: many V4L2-style setters/getters such as `atomisp_gdc_cac()`, `atomisp_low_light()`, `atomisp_nr()`, `atomisp_tnr()`, `atomisp_color_effect()`, `atomisp_digital_zoom()`, `atomisp_video_stable()`, `atomisp_3a_stat()`.

Dependencies:
- Linux kernel/V4L2/media core: `v4l2_subdev_call*`, `v4l2_event_queue`, media links, vb2, workqueues, spinlocks, mutexes, PCI config space access.
- AtomISP CSS compatibility layer from `atomisp_compat.h`: nearly all stream/pipeline/buffer/config programming routes through `atomisp_css_*`.
- AtomISP internal state from `atomisp_internal.h` and format/parameter structs from `atomisp.h`.
- Low-level ISP/SoC interfaces: `iosf_mbi_*`, IRQ helpers, MMIO `readl`, `wbinvd()`.

Integration role:
- Central orchestration point for runtime behavior. It accepts user/kernel control requests, configures sensor and ISP graph state, queues/dequeues CSS buffers, translates firmware/hardware events into V4L2 events, and handles recovery when CSS/ISP asserts or MIPI receiver faults occur.

Risks:
- Concurrency is delicate: ISR, threaded ISR, workqueue recovery, vb2 queue state, and per-frame parameter queues all touch shared state guarded by mixed `mutex`/`spinlock`/atomics.
- Several user-copy and dynamic-allocation paths (`morph`, `shading`, `dvs2`, `6axis`, `framebuffer`) have partial-failure cleanup paths that are easy to regress.
- Format negotiation has hardware-generation conditionals (`IS_ISP2401`, `IS_MOFD`) and padding/crop heuristics; small changes can break copy mode, DVS envelope sizing, or raw/YUV path assumptions.
- `atomisp_buf_done()` has a `requeue` variable that is always false in the visible code; if intended recycling behavior exists elsewhere, this path deserves validation.
- Raw buffer lock helpers have inverted-looking semantics in `__is_raw_buffer_locked()` / `__clear_raw_buffer_bitmap()` and should be read carefully before modification.

Study notes:
- Read in slices: format negotiation, buffer completion, parameter-copy/apply, then recovery/IRQ.
- Track the state carriers: `asd->params`, `asd->stream_env[]`, `pipe->buffers_*`, `pipe->frame_params[]`, `isp->inputs[]`.
- The file is effectively the control-plane glue for older Intel camera firmware; most “real” ISP actions are delegated to `atomisp_css_*` wrappers.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_cmd.h`

Purpose: public prototype/constant header for the command layer implemented in `atomisp_cmd.c`.

Important symbols/configuration:
- PCI/MSI bit definitions: `MSI_ENABLE_BIT`, `INTR_DISABLE_BIT`, `BUS_MASTER_ENABLE`, `MEMORY_SPACE_ENABLE`, `INTR_IER`, `INTR_IIR`.
- Declares the major control surfaces: reset/power/frequency scaling, IRQ handlers, format negotiation, parameter programming, buffer completion, sensor input selection, raw-buffer lock/unlock, and event injection.
- Exposes helper entry points used across the driver, including `atomisp_get_padding()`, `atomisp_try_fmt()`, `atomisp_set_fmt()`, `atomisp_apply_css_parameters()`, `atomisp_handle_parameter_and_buffer()`, `atomisp_free_css_parameters()`.

Dependencies:
- Pulls in UAPI-ish AtomISP definitions from `../../include/linux/atomisp.h`.
- Depends on V4L2/video core types, `atomisp_internal.h`, and CSS headers `ia_css_types.h` / `ia_css.h`.

Integration role:
- This is the interface contract between the command module and the rest of the driver. It exposes which functions are expected to be callable from file ops, subdev ops, interrupt setup, and CSS integration code.

Risks:
- The header exposes a very broad API surface; tight coupling is high.
- There are declarations without visible implementations in the provided subset, e.g. `atomisp_get_invalid_frame_num()` and `get_atomisp_format_bridge_from_mbus()`, so callers rely on definitions elsewhere.
- One prototype uses `struct atomisp_video_pipe *asd` in `atomisp_flush_params_queue()`; naming is harmless but misleading.

Study notes:
- Use this file as an index into `atomisp_cmd.c`.
- Group the prototypes mentally into: IRQ/recovery, format/input selection, parameter copy/apply, per-feature controls, and raw-buffer utilities.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_common.h`

Purpose: small shared definitions for AtomISP format/padding/common constants.

Important symbols/configuration:
- Global externs: `dbg_level`, `dbg_func`, `pad_w`, `pad_h`.
- Hardware/pipeline constants: `ISP2400_MIN_PAD_W`, `ISP2400_MIN_PAD_H`, `CSS_DTRACE_VERBOSITY_LEVEL`, `CSS_DTRACE_VERBOSITY_TIMEOUT`, `MRFLD_MAX_ZOOM_FACTOR`, `ATOMISP_CSS_ISP_PIPE_VERSION_2_7`.
- Format descriptors:
- `struct atomisp_format_bridge`: maps V4L2 pixel format to media bus code, CSS frame format, bit depth, description, and planar/non-planar handling.
- `struct atomisp_fmt`: flattened format descriptor with size/layout/bayer-order fields.

Dependencies:
- Depends on AtomISP public structs from `atomisp.h`, media-bus definitions, vb2 V4L2 types, compat layer, and CSS core header.

Integration role:
- Supplies the format metadata used by `atomisp_cmd.c` during `try_fmt`, padding calculation, bytesperline/sizeimage derivation, and sensor/ISP format conversion decisions.

Risks:
- `pad_w`/`pad_h` are global mutable state; correctness depends on how consistently they are maintained elsewhere.
- `atomisp_format_bridge` is central to format negotiation, so mismatches between `pixelformat`, `mbus_code`, `depth`, and `sh_fmt` can cascade into broken sensor setup or buffer sizing.

Study notes:
- `struct atomisp_format_bridge` is the key type to keep in mind when reading format-selection code.
- The minimum padding constants explain why `atomisp_get_padding()` in `atomisp_cmd.c` has hardware-specific adjustments.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat.h`

Purpose: compatibility-layer interface between the PCI/V4L2 driver and the underlying AtomISP CSS firmware/runtime.

Important symbols/configuration:
- Metadata buffer carrier: `struct atomisp_metadata_buf`.
- CSS lifecycle/API surface: `atomisp_css_init()/uninit()`, `atomisp_css_start()/stop()`, `atomisp_create_pipes_stream()/destroy_pipes_stream()`, `atomisp_css_update_stream()`.
- IRQ/buffer primitives: `atomisp_css_irq_translate()`, RX IRQ info helpers, queue/dequeue helpers for frame/3A/DIS/metadata buffers.
- Stream/input programming: many `atomisp_css_isys_*` and `atomisp_css_input_*` functions, plus port/bayer/format/two-ppc/DZ/online-mode configuration.
- Output/viewfinder and frame-info getters for copy/preview/capture/video pipes.
- Parameter/config getters/setters: tables, DIS/DVS, zoom, WB/OB/DP/DE/NR/EE/TNR/CTC/gamma/3A/formats, shading/morph allocation/free, raw exp-id APIs, `atomisp_css_valid_sof()`.

Dependencies:
- Includes `atomisp_compat_css20.h`, `atomisp.h`, and relies heavily on CSS types such as `ia_css_*`, `mipi_port_id`, and driver-owned AtomISP structures.

Integration role:
- This header defines the abstraction boundary that lets `atomisp_cmd.c` remain mostly policy/orchestration code while CSS-specific implementation lives elsewhere. Almost every hardware/firmware action in the command layer routes through one of these declarations.

Risks:
- The API is very large and stateful; ordering requirements are implied by naming rather than enforced by types.
- Many operations accept raw pointers to driver-managed structures and buffers, so lifetime/ownership bugs can cross the compat boundary easily.
- Hardware-generation differences are hidden behind this layer, which is convenient but makes debugging control-flow harder.

Study notes:
- When `atomisp_cmd.c` seems to “set” something, the actual firmware-facing behavior usually lives behind one of these prototypes.
- Useful mental buckets: lifecycle, buffer transport, input/isys setup, pipe output/viewfinder setup, and parameter/table management.
