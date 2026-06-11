# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_cmd.c

Source group: `group-003320-21a073e288d3`
Grouped report: `Docs/researches/groups/group-003320-21a073e288d3_research.md`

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
