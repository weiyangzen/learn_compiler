## `sources/bpf-next/drivers/gpu/host1x/tegra114-mipi.c`
- Tegra MIPI calibration/pad-power provider for multiple SoCs. It exposes `tegra_mipi_ops` (`enable`, `disable`, `start_calibration`, `finish_calibration`) and registers through `devm_tegra_mipi_add_provider()`.
- Key structure is `struct tegra_mipi_soc`: per-SoC pad layout, clock-lane presence, bias settings, and calibration constants. `tegra114_mipi_start_calibration()` programs pad registers, selects active pads from `mipidev->pads`, starts hardware calibration, then `tegra114_mipi_finish_calibration()` polls `MIPI_CAL_STATUS`.
- Integration is DT-driven via `tegra_mipi_of_match[]`; `probe()` maps MMIO, gets a prepared clock, and stores provider state. Risks/study notes: start/finish split clock+mutex lifetime across two calls, so callers must pair them correctly; `usage_count` can underflow on mismatched disable; `tegra114_mipi_power_down()` enables the clock but never visibly disables it in this file, which is worth verifying.

## `sources/bpf-next/drivers/gpu/ipu-v3/Kconfig`
- Declares `CONFIG_IMX_IPUV3_CORE` as the build gate for the i.MX5/i.MX6 IPUv3 core driver family.
- Depends on `SOC_IMX5 || SOC_IMX6Q || COMPILE_TEST`, plus `DRM || !DRM` to avoid an invalid built-in IPU core when DRM is modular.
- Selects `BITREVERSE`, `GENERIC_IRQ_CHIP`, and `GENERIC_ALLOCATOR` when DRM is enabled; this reflects dependencies used by rotation/format code and IRQ domain setup.

## `sources/bpf-next/drivers/gpu/ipu-v3/Makefile`
- Builds the composite `imx-ipu-v3.o` from the core IPU submodules: common, CPMEM, CSI, DC, DI, DP, DMFC, IC, CSC, image-convert, SMFC, and VDI.
- Conditionally adds `ipu-pre.o` and `ipu-prg.o` under `CONFIG_DRM`, so tiled-buffer preprocessing is a DRM-only extension in this slice.
- The file effectively documents subsystem layering: shared core always present, display-format helper blocks optional.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-common.c`
- Central IPUv3 core driver: SoC type tables, probe/remove, submodule init/teardown, irq-domain setup, child device creation, and many exported helpers for colorspace, rotation, module gating, IDMAC buffer/channel control, and FSU channel linking.
- Important symbols include `ipu_drm_fourcc_to_colorspace()`, `ipu_pixelformat_to_colorspace()`, `ipu_degrees_to_rot_mode()`, `ipu_idmac_*()` buffer/channel helpers, `ipu_module_enable()/disable()`, `ipu_fsu_link()/unlink()`, and `ipu_submodules_init()`. `client_reg[]` maps DT graph port order to spawned child devices.
- Dependencies span most files in this directory plus DRM fourcc, V4L2 pixel formats, DT graph APIs, and generic IRQ chips. Risks/study notes: many register operations encode undocumented hardware behavior (`IPU_CHA_CUR_BUF`, write-one-to-clear paths); initialization order is strict with unwind labels; global client IDs and DT port order make integration topology-sensitive.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-cpmem.c`
- Programs CPMEM channel parameter RAM: bitfield read/write helpers, format selection, buffer/stride/UV offset setup, rotation, interlaced scan handling, and debug dump support.
- Core interfaces are `ipu_cpmem_set_fmt()`, `ipu_cpmem_set_image()`, `ipu_cpmem_set_buffer()`, `ipu_cpmem_set_rotation()`, and `ipu_cpmem_set_yuv_planar_full()`. `v4l2_pix_fmt_to_drm_fourcc()` normalizes V4L2 memory formats into the DRM-style format handling used here.
- Integration role is low-level DMA descriptor programming for the rest of the IPU stack, especially `ipu-image-convert.c`. Risks/study notes: bitfield helper masks use `(1 << size) - 1`, so adding 32-bit-wide fields would be unsafe; `ipu_cpmem_set_image()` calls `ipu_cpmem_set_fmt()` but does not check its return value, so unsupported formats can leak into later offset logic.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-csi.c`
- CSI front-end configuration layer for parallel, BT.656/1120, and MIPI CSI-2 capture paths. It translates media-bus formats into CSI register fields, sets timing/polarity, windowing, downsize, skip, destination, and per-VC MIPI data types.
- Key symbols are `mbus_code_to_bus_cfg()`, `fill_csi_bus_cfg()`, `ipu_csi_init_interface()`, `ipu_csi_set_bt_interlaced_codes()`, `ipu_csi_set_mipi_datatype()`, and `ipu_csi_set_dest()`. `ipu_csi_get()/put()` expose a simple exclusive-use handle.
- It depends on V4L2 media-bus/framefmt definitions and on module gating from `ipu-common.c`. Risks/study notes: interlaced BT.656 support is hard-coded to 720x480 NTSC and 720x576 PAL; unsupported bus/code combinations return `-EINVAL`; exclusivity is a single `inuse` flag rather than a refcount.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-dc.c`
- Implements the Display Controller microcode/event engine: DC channel allocation, display bus-format mapping, template programming, and synchronous display channel setup.
- Important pieces are `ipu_dc_init_sync()`, `dc_link_event()`, `dc_write_tmpl()`, and the `ipu_bus_format_to_map()`/`ipu_dc_map_config()` mapping logic. `ipu_dc_init()` seeds hard-coded channel defaults and the RGB/BGR/LVDS byte-lane maps.
- Integration role is the backend that turns DI timing into actual display fetch/write behavior. Risks/study notes: channel offsets and template word reservations are hard-coded; unsupported media-bus formats hit `WARN_ON` and fall through to RGB24 mapping, which would be hazardous if callers pass unexpected formats.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-di.c`
- Programs the Display Interface timing generator: clock source/divider selection, sync counters, progressive/interlaced waveform generation, and panel polarity handling.
- Key interfaces are `ipu_di_adjust_videomode()`, `ipu_di_init_sync_panel()`, `ipu_di_enable()/disable()`, and internal helpers `ipu_di_config_clock()` plus `ipu_di_sync_config_*()`. The DI logic feeds pixel-active/hsync/vsync timing expected by DC.
- Dependencies include the DI clocks (`di0`/`di1`), IPU bus clock, display flags, and DC integration. Risks/study notes: several paths rely on magic offsets documented only in comments; global mutexes serialize all DI instances; the clock-selection path can reprogram the upstream DI clock and accepts about 1% timing error.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-dmfc.c`
- Thin wrapper for DMFC FIFO/channel configuration used by display DMA flows. It maps a few IPU channels to DMFC register fields and manages module enable refcounting.
- Important symbols are `dmfcdata[]`, `ipu_dmfc_get()`, `ipu_dmfc_enable_channel()/disable_channel()`, and `ipu_dmfc_config_wait4eot()`, which toggles end-of-transfer behavior based on FIFO depth versus line width.
- Integration role is narrow but important for display bandwidth arbitration. Risks/study notes: supported channels are fixed and sparse; `ipu_dmfc_put()` is empty, so lifetime is implicit; slot counts are preseeded only for known display channels.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-dp.c`
- Display Processor/compositor control: flow allocation, foreground/background enable, global alpha, foreground window position, and DP-side CSC programming.
- Main symbols are `ipu_dp_setup_channel()`, `ipu_dp_csc_init()`, `ipu_dp_enable_channel()/disable_channel()`, `ipu_dp_set_global_alpha()`, and `ipu_dp_set_window_pos()`. CSC placement depends on whether FG/BG input colorspaces match the output colorspace.
- It integrates with `ipu_srm_dp_update()` from `ipu-common.c` and uses DRM color-encoding/range enums. Risks/study notes: the `range` parameter is passed through but not used in the visible CSC table selection; `ipu_dp_get()/put()` do not use locking around `in_use`; CSC routing assumes callers update foreground/background state coherently.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-ic-csc.c`
- Pure coefficient-selection logic for Image Converter CSC: RGB<->RGB, YUV<->YUV, and RGB<->YUV conversions across BT.601/BT.709 and full/limited quantization.
- Important symbols are the `ipu_ic_csc_params` tables, `calc_csc_coeffs()`, `__ipu_ic_calc_csc()`, and `ipu_ic_calc_csc()`. `QUANT_MAP()` reduces quantization handling to a full-vs-limited choice.
- Integration role is to provide CSC parameter blocks consumed by `ipu-ic.c`. Risks/study notes: only BT.601 and BT.709 are handled here; unsupported encodings return `-ENOTSUPP`; the logic is table-driven and easy to audit but not extensible without adding new tables.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-ic.c`
- Manages Image Converter tasks (encoder, viewfinder, post-processor): resize coefficient generation, CSC TPMEM programming, task enable/disable, rotator usage tracking, and IDMAC-facing per-channel setup.
- Key symbols are `ipu_ic_task_init_rsc()`, `ipu_ic_task_idma_init()`, `ipu_ic_task_enable()/disable()`, `calc_resize_coeffs()`, and `init_csc()`. `ic_task_reg[]` and `ic_task_bit[]` define task-specific register layouts and control bits.
- It is the main compute block underneath `ipu-image-convert.c`. Risks/study notes: resize rejects >4096 input, >1024 output, or >4:1 downsize; channel semantics are hard-coded in a large switch on channel number; rotation/graphics flags are stateful and only cleared on disable.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-image-convert.c`
- High-level queued image conversion engine built on IC + IDMAC. It validates formats, splits oversized jobs into seam-aware tiles, supports optional 90-degree rotation via the IRT and intermediate DMA buffers, queues async runs, and completes work from EOF IRQs.
- Important interfaces are `ipu_image_convert_adjust()`, `ipu_image_convert_verify()`, `ipu_image_convert_prepare()`, `ipu_image_convert_queue()`, `ipu_image_convert_abort()`, and `ipu_image_convert_unprepare()`. Internally, `calc_image_resize_coefficients()`, `find_seams()`, `calc_tile_resize_coefficients()`, `convert_start()`, and `eof_irq()` are the core scheduling/math pieces.
- This file is the strongest integrator in the subset, depending on CPMEM, IC, CSC, IDMAC, IRQ mapping, DMA allocation, and rotation helpers. Risks/study notes: state management is complex and concurrency-heavy; double-buffering is explicitly disabled for planar formats or per-tile-varying jobs because shared CPMEM UV offsets and coefficients cannot vary per buffer; abort may wait up to 10 seconds before force-stopping hardware.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-pre.c`
- PRE driver for tiled/linear framebuffer prefetch and reformat into IRAM staging memory. It exposes lookup/get/put/configure/update routines and maintains a safe update window while streaming.
- Key symbols are `ipu_pre_lookup_by_phandle()`, `ipu_pre_get_available_count()`, `ipu_pre_get()/put()`, `ipu_pre_configure()`, `ipu_pre_update()`, and modifier handling in `ipu_pre_configure_modifier()`. It supports `DRM_FORMAT_MOD_LINEAR`, `DRM_FORMAT_MOD_VIVANTE_TILED`, and `DRM_FORMAT_MOD_VIVANTE_SUPER_TILED`.
- Integration role is as a helper engine consumed by PRG. Risks/study notes: update waits on a polled “safe window” heuristic with a fixed timeout; probe permanently enables the AXI clock until remove; the visible logic assumes single-buffer tiled modes and one-plane formats downstream.

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-prg.c`
- PRG driver that fronts selected display IDMAC channels with PRE-backed preprocessing, buffer address rewriting, modifier handling, and runtime-PM-managed register programming.
- Important symbols are `ipu_prg_lookup_by_phandle()`, `ipu_prg_present()`, `ipu_prg_format_supported()`, `ipu_prg_channel_configure()/disable()`, and the fixed IPU-to-PRG channel mapping in `ipu_prg_ipu_to_prg_chan()`. PRE allocation/muxing happens in `ipu_prg_get_pre()`.
- Integration role is an optional DRM-only augmentation for i.MX6QP-class display paths. Risks/study notes: channel-to-PRE routing is rigid and board-mux-sensitive via IOMUXC GPR bits; `ipu_prg_channel_configure()` assumes atomic/serialized callers and updates active channels in place; PM/polling paths do not visibly inspect `pm_runtime_get_sync()` or `readl_poll_timeout()` failure returns beyond best effort.
