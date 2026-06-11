## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_defs.h`
Central constants/macro contract shared by host code and ISP firmware: fixed-point shifts, Bayer/YUV bit depths, BDS factor encodings, pipe-version preprocessor aliases, sensor/grid/table limits, and sizing formulas for shading, morphing, 3A, VF, and internal widths. Dependencies are `linux/math.h` and `isp.h`; the main risk is ABI drift because several comments explicitly require these macros to stay synchronized with public enums/firmware logic and many rules must remain macros, not runtime code.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_firmware.c`
Implements firmware parsing/loading: `setup_binary()` copies SP code into `vmalloc` storage, `sh_css_load_blob_info()` validates blob layout/alignment and extracts names plus ISP memory-offset tables, and `sh_css_load_firmware()` populates global `sh_css_sp_fw`, `sh_css_blob_info`, and `sh_css_num_binaries`. Integration is the host-side firmware bootstrap for AtomISP; notable risks are that version mismatch is only logged because `sh_css_check_firmware_version()` always returns `false`, and several error exits in `sh_css_load_firmware()` can leave partially allocated global state until `sh_css_unload_firmware()` runs.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_firmware.h`
Public firmware-loader interface and ABI header for the userspace-supplied firmware package header `struct sh_css_fw_bi_file_h`; it exports firmware globals and lifecycle helpers such as `sh_css_load_firmware()`, `sh_css_unload_firmware()`, and `sh_css_load_blob()`. Its integration role is small but critical: other host code relies on these globals as the authoritative loaded-firmware description.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_frac.h`
Defines signed/unsigned fixed-point fitting helpers for packing generic 16-bit-precision values into ISP register-width values via `sDIGIT_FITTING()` and `uDIGIT_FITTING()`. It depends on `mamoiada_params.h` for `ISP_VEC_ELEMBITS` and is used in parameter conversion paths; study the shift/clamp rules because the helpers only downshift/truncate and never rescale upward.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_host_data.c`
Tiny ownership wrapper around `struct ia_css_host_data`: `ia_css_host_data_allocate()` allocates the descriptor plus a `kvmalloc()` buffer and `ia_css_host_data_free()` releases both. This is a staging container used elsewhere before pushing converted parameter blobs into HMM/DDRAM; risk is low aside from the `size_t` to `uint32_t` cast stored in `me->size`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_hrt.c`
Low-level hardware-runtime helpers: `sh_css_hrt_system_is_idle()` checks SP/ISP idle bits and FIFO channel emptiness, while `sh_css_hrt_sp_wait()` busy-waits until the SP becomes idle or a software IRQ fires. Dependencies are the inlined hardware access layers (`sp.h`, `isp.h`, `irq.h`, `fifo_monitor.h`, `event_fifo.h`); the main risk is polling-based wait logic with no real timeout/error escalation.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_hrt.h`
Declares SP/HRT control entry points used by higher layers, including `sh_css_hrt_sp_wait()` and `sh_css_hrt_system_is_idle()`. It is the thin API boundary for the low-level runtime control layer.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_internal.h`
Core host/SP/ISP ABI header: it defines command/event enums that must stay synchronized elsewhere, the DDR address map structs with `static_assert` size checks, SP configuration/pipeline/stage/group layouts, HMM buffer transport structs, queue sizing, and many host-side helper prototypes. This file is the integration center for cross-processor shared memory layout; the dominant risk is silent firmware breakage from any layout/enum change, especially in structs explicitly marked as part of the firmware ABI such as `sh_css_sp_config`, `sh_css_hmm_buffer`, `host_sp_communication`, and `host_sp_queues`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_legacy.h`
Compatibility layer for the older CSS pipe API: defines legacy `enum ia_css_pipe_id`, `ia_css_pipe_extra_config`, legacy creation helpers, and deprecated entry points like `sh_css_set_black_frame()` and ISP2400-only `sh_css_enable_cont_capt()`. Integration is transitional/backward-compatible control flow, so study notes should treat it as API glue rather than new design.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_metrics.c`
Optional diagnostics module for PC histograms and frame counts: `sh_css_metrics_start_binary()` allocates per-binary histograms, `sh_css_metrics_sample_pcs()` samples ISP sink/PC registers, and `sh_css_metrics_start_frame()` increments global frame metrics. Risks: SP sampling is compiled out via `if (sp_histogram && 0)`, histogram allocation failure paths are partial, and there is no explicit bounds guard on sampled PCs against histogram length.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_metrics.h`
Defines the diagnostic data structures (`sh_css_pc_histogram`, `sh_css_binary_metrics`, `sh_css_metrics`) and exposes the sampling API. It exists mainly so binaries/pipelines can attach instrumentation state without pulling the implementation file.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mipi.c`
Manages buffered-sensor MIPI frame buffers: it computes buffer sizes (`ia_css_mipi_frame_calculate_size()`, `calculate_mipi_buff_size()`), tracks per-port allocation refcounts, allocates/free frames and metadata, and hands buffers to the SP via host2sp updates plus `IA_CSS_PSYS_SW_EVENT_MIPI_BUFFERS_READY`. Dependencies span stream/pipe/frame/metadata APIs, `sh_css_sp`, and the global `my_css`; risks are the duplicated size-calculation logic, the ISP2401 width-padding workaround, and complex partial-allocation/error paths around metadata/frame ownership.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mipi.h`
Header for the MIPI buffer lifecycle helpers: `mipi_init()`, `allocate_mipi_frames()`, `free_mipi_frames()`, and `send_mipi_frames()`. It is a narrow API over the more stateful implementation in `sh_css_mipi.c`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mmu.c`
Small MMU control layer: `ia_css_mmu_invalidate_cache()` pokes an SP DMEM flag at the firmware-provided `invalidate_tlb` address, and `sh_css_mmu_set_page_table_base_index()` programs every MMU instance then invalidates caches. Integration is direct HW/MMU coordination with the running SP; risk is hard dependency on firmware symbol correctness and the assumption that DMEM is only safe while SP is running.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_dvs.c`
Builds and manages 6-axis DVS coordinate tables plus DVS statistics dispatch: `generate_dvs_6axis_table()` creates default Y/UV coordinate grids from frame size and envelope offset, `generate_dvs_6axis_table_from_config()` clones an existing config, and `ia_css_dvs_statistics_get()` routes DVS1 vs DVS2 decoding. Integration is the host-side producer of GDC/DVS warp inputs; main risks are many heap allocations per table, implicit YUV420 geometry assumptions, and dimension-sensitive copy paths.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_dvs.h`
Numeric definitions for DVS geometry and storage, including block sizes, block-count macros, coordinate fractional bits, `DVS_6AXIS_BYTES(binary)`, and the supported interpolation mode `DVS_GDC_INTERP_METHOD`. Study note: this header is the sizing contract that `sh_css_param_dvs.c` and `sh_css_params.c` rely on when allocating/storing warp tables.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_shading.c`
Implements shading-table preparation: `crop_and_interpolate()` bilinearly resamples source shading grids while accounting for cropping/padding, `prepare_shading_table()` adapts a sensor/full-res table to a binary’s SC grid/BDS/binning, and alloc/free helpers manage table memory. Integration is the SC parameter conversion path before DDR upload; risk is high arithmetic subtlety because the code mixes signed padding/cropping math, legacy vs non-legacy modes, and sensor/binning/BDS scaling in one flow.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_shading.h`
Declares the shading-table helpers used by the parameter subsystem: identity-table generation and `prepare_shading_table()`. It is the thin public surface for the shading conversion logic.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params.c`
Primary host-side ISP parameter engine. It owns default tables/configs, allocates DDR/HMM-backed parameter buffers, converts/stores FPN/shading/morph/DVS/MACC and ISP memory initializers, manages stream/global/per-frame ISP configs, computes zoom/motion-derived UDS/crop state, serializes `sh_css_sp_group`/stage structs to DDR, reference-counts parameter-set blobs, and enqueues them to SP queues in `sh_css_param_update_isp_params()`. Dependencies are extensive across firmware, HMM/MMGR, kernel host interfaces for many ISP kernels, queues, GDC, MIPI, shading, DVS, and shared ABI headers; the main study path is `ia_css_stream_isp_parameters_init()` -> `sh_css_init_isp_params_from_global/config()` -> `sh_css_param_update_isp_params()` -> `sh_css_params_write_to_ddr_internal()`, and the biggest risks are ABI/layout fragility, large global mutable state, manual refcount/lifetime management, legacy branches kept alive intentionally, and error handling that sometimes reports invalid combinations (for example DPC+BDS) while still pushing updates for internal testing.
