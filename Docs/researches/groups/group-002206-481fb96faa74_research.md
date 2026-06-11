## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.c`
Purpose: implements the Rockchip CIF DVP capture backend: SoC-specific input/output format tables, register maps, DVP stream start/stop/reset/crop, ISR handling, and interface/stream registration. Key symbols are `dvp_out_fmts`, `px30_dvp_in_fmts`, `rk3568_dvp_in_fmts`, the two `rkcif_*_dvp_match_data` descriptors, low-level register helpers (`rkcif_dvp_{read,write,get_addr}`), and the runtime hooks wired into `struct rkcif_stream`.

Dependencies/integration: relies on `rkcif-common.h` data structures, `rkcif-interface.c` format lookup/crop plumbing, `rkcif-stream.c` ping-pong DMA handling, and register bit definitions in `rkcif-regs.h`; `rkcif-dev.c` calls `rkcif_dvp_register()` and dispatches `rkcif_dvp_isr()`. Risks/study notes: format support is table-driven and SoC-dependent, some advertised formats like `RGB888_1X24` lack explicit `dvp_fmt_val`, raw paths force `VIR_LINE_WIDTH = width * 2`, and DVP interrupt handling validates only `lastline` against configured height before resetting capture, so frame-corruption diagnosis hinges on these status registers.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.h`
Purpose: exports the DVP capture backend API and SoC match-data descriptors. Important symbols are `rkcif_px30_vip_dvp_match_data`, `rkcif_rk3568_vicap_dvp_match_data`, and the lifecycle/ISR entry points `rkcif_dvp_{register,unregister,isr}`.

Dependencies/integration: includes only `rkcif-common.h`, so it is the minimal public contract used by `rkcif-dev.c`. Study note: this header is intentionally thin; most behavior is encoded in the match-data structures defined in the `.c` file.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.c`
Purpose: implements the CIF MIPI capture DMA side: output/input format tables, RK3568 register layout, per-stream register accessors, buffer queueing, stream programming, crop programming, ISR dispatch, and interface/stream registration. Important symbols are `mipi_out_fmts`, `mipi_in_fmts`, `rkcif_rk3568_vicap_mipi_match_data`, `rkcif_rk3568_mipi_ctrl0()`, and the per-interface/per-stream register mapping helpers.

Dependencies/integration: consumes `rkcif-common.h`, `rkcif-stream.c`, and `rkcif-interface.c`; it is registered/unregistered and IRQ-dispatched from `rkcif-dev.c`. Risks/study notes: only one MIPI block is described here (`mipi_num = 1`) but four virtual stream IDs are exposed; `ctrl0` programming is format-type driven and compact/raw packing support is per-format, so pixel-format table entries are effectively ABI for userspace capture behavior.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.h`
Purpose: declares the MIPI capture backend interface and the RK3568 match-data descriptor. Important symbols are `rkcif_rk3568_vicap_mipi_match_data` and `rkcif_mipi_{register,unregister,isr}`.

Dependencies/integration: used by `rkcif-dev.c` to compose the platform driver. Study note: like the DVP header, the real hardware contract is mostly encoded in the exported match-data struct.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-common.h`
Purpose: central type/configuration header for the newer `rkcif` driver, defining interface/stream IDs, format descriptors, per-stream DMA state, per-interface subdevice state, SoC match-data, and the top-level `rkcif_device`. Important symbols include `struct rkcif_input_fmt`, `struct rkcif_output_fmt`, `struct rkcif_stream`, `struct rkcif_interface`, `struct rkcif_{dvp,mipi}_match_data`, and `struct rkcif_match_data`.

Dependencies/integration: shared by every `rkcif` compilation unit and tied to Linux media/V4L2/vb2 core types. Risks/study notes: unions in format structs mean DVP and MIPI metadata are mutually exclusive interpretations; `interfaces[]` is sized by enum layout, and `has_ids`/`has_scaler` in match data materially change how many streams exist and how registers are programmed.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-dev.c`
Purpose: top-level platform driver for `rockchip-cif`, providing OF match tables, clock lists, probe/remove, runtime PM, async notifier binding, and shared IRQ fanout to DVP and MIPI backends. Important symbols are the SoC `rkcif_match_data` instances, `rkcif_probe()`, `rkcif_remove()`, `rkcif_isr()`, and the notifier callbacks.

Dependencies/integration: stitches together `rkcif-capture-dvp`, `rkcif-capture-mipi`, media-device/v4l2-device registration, reset control, GRF regmap lookup, and runtime PM. Risks/study notes: probe tolerates missing GRF by nulling `rkcif->grf`, runtime suspend asserts/deasserts reset before clocks are disabled, and registration order matters because DVP must be unwound if MIPI registration fails.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-interface.c`
Purpose: implements the `rkcif` interface/crop abstraction as a V4L2 subdevice with sink/source pads, routing, format propagation, crop state, remote endpoint parsing, and stream enable/disable forwarding. Important symbols are `rkcif_interface_{set_fmt,get_sel,set_sel,set_routing}`, `rkcif_interface_enable_streams()`, `rkcif_interface_register()`, and `rkcif_interface_find_input_fmt()`.

Dependencies/integration: depends on V4L2 subdev state/routing APIs and on `struct rkcif_interface` from `rkcif-common.h`; capture backends install `set_crop` callbacks that this layer invokes before upstream streaming begins. Risks/study notes: DVP crop is treated as one global setting for all IDs, default routing is a single active route, and endpoint parsing accepts only BT656/parallel for DVP, so DT bus typing directly gates registration.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-interface.h`
Purpose: exports the interface-subdevice registration/unregistration and input-format lookup helpers. Important symbols are `rkcif_interface_{register,unregister,find_input_fmt}`.

Dependencies/integration: used by DVP/MIPI capture backends during entity creation. Study note: this is the boundary between hardware-specific DMA code and the generic media-controller-facing interface layer.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-regs.h`
Purpose: register/bitfield catalog for the newer `rkcif` driver, covering DVP control/status bits, GRF fields, helper macros, and enum indices for abstract register tables. Important symbols are `RKCIF_XY_COORD`, the many `RKCIF_FORMAT_*` bitfields, `RK3568_GRF_*`, and the `enum rkcif_*_register_index` values used as indirect register IDs.

Dependencies/integration: consumed by all `rkcif` source files, especially the match-data register arrays in DVP/MIPI backends. Risks/study notes: register access is deliberately indirect via enum-indexed tables, so adding SoC support means filling these tables correctly; `RKCIF_REGISTER_NOTSUPPORTED` is a sentinel, not a real address.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-stream.c`
Purpose: generic DMA/video-node layer for `rkcif`, handling vb2 queue ops, ping-pong buffering, dummy-buffer fallback, format negotiation, link validation, runtime PM, and pipeline start/stop. Important symbols are `rkcif_stream_pingpong()`, `rkcif_stream_start_streaming()`, `rkcif_stream_stop_streaming()`, `rkcif_stream_register()`, and `rkcif_stream_find_output_fmt()`.

Dependencies/integration: backend-specific hooks (`queue_buffer`, `start_streaming`, `stop_streaming`) are injected by DVP/MIPI registration; interface subdev streaming is enabled via `v4l2_subdev_enable_streams()`. Risks/study notes: non-mplane userspace formats are expanded into multiple DMA component addresses manually, stop waits up to 1s for ISR-driven shutdown, and dummy-buffer size/address layout assumes planes are tightly stacked based on `bytesperline * height`.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-stream.h`
Purpose: public declarations for the generic `rkcif` stream/video-node layer. Important symbols are `rkcif_stream_pingpong()`, `rkcif_stream_{register,unregister}`, and `rkcif_stream_find_output_fmt()`.

Dependencies/integration: included by DVP/MIPI backends to attach generic stream behavior. Study note: the header exposes only coordination hooks; queueing/state logic stays internal to the `.c`.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/Kconfig`
Purpose: build-time configuration for the older/full `rkisp1` ISP driver. Important configuration: `VIDEO_ROCKCHIP_ISP1` depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `OF`, selects media-controller, subdev API, vb2 backends, `GENERIC_PHY_MIPI_DPHY`, and `V4L2_ISP`.

Integration/study notes: this is the entry point enabling `rockchip-isp1` as built-in or module; selected symbols show the driver spans subdev media graphs, DMA-contig capture, vmalloc metadata paths, and MIPI D-PHY control.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/Makefile`
Purpose: object list for the `rockchip-isp1` module. Important configuration: `rockchip-isp1-y` aggregates capture/common/csi/dev/isp/resizer/stats/params objects, with `rkisp1-debug.o` added under `CONFIG_DEBUG_FS`.

Integration/study notes: the Makefile makes the component split explicit; `rkisp1-debug.c` is optional and purely debugfs-facing.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-capture.c`
Purpose: implements `rkisp1` mainpath/selfpath video capture: format tables, MI register programming, buffer lifecycle, ISR frame completion, vb2 ops, userspace format ioctls, and capture device registration. Important symbols are `rkisp1_{mp,sp}_fmts`, `struct rkisp1_capture_fmt_cfg`, path-specific ops/config tables, `rkisp1_set_next_buf()`, `rkisp1_handle_buffer()`, and the vb2/pipeline start-stop flow.

Dependencies/integration: relies on `rkisp1-common.h`, MI/ISP register definitions, resizer/ISP subdevices, runtime PM, and shared ISR flow from `rkisp1-dev.c`. Risks/study notes: format support is heavily feature-gated (`MAIN_STRIDE`, `SELF_PATH`, `DMA_34BIT`), Y/C and U/V swap behavior differs by planar/semiplanar/packed formats, and stop is shadow-register synchronized through frame-end IRQs, so timing bugs show up as `stop_timeout` or dropped frames.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-common.c`
Purpose: shared lookup/helpers for `rkisp1`, mainly the supported mbus-code table, crop adjustment helpers, and black-level register permutation for Bayer patterns. Important symbols are `rkisp1_formats[]`, `rkisp1_mbus_info_get_by_{index,code}()`, `rkisp1_sd_adjust_crop{,_rect}()`, and `rkisp1_bls_swap_regs()`.

Dependencies/integration: consumed by CSI, ISP, capture, and likely other blocks for format validation and geometry normalization. Study note: the mbus table is the authoritative mapping from media-bus code to pixel encoding, MIPI DT, bus width, Bayer pattern, and pad direction.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-common.h`
Purpose: master header for `rkisp1`, defining feature flags, device topology objects, buffer containers, capture/stats/params/resizer/CSI/ISP structs, helper APIs, and ISR/register entry points. Important symbols include `struct rkisp1_device`, `struct rkisp1_capture`, `struct rkisp1_mbus_info`, `rkisp1_has_feature()`, `rkisp1_path_count()`, and the register access helpers `rkisp1_{read,write}`.

Dependencies/integration: shared across the whole `rkisp1` driver and binds Linux media, vb2, control, PM-domain, and platform concepts into one device model. Risks/study notes: many behaviors are encoded as feature bits instead of separate drivers, so reading any `.c` file requires checking `rkisp1->info->features` first.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.c`
Purpose: internal CSI-2 receiver subdevice for `rkisp1`, covering sensor linking, MIPI receiver/D-PHY configuration, IRQ handling, pad format negotiation, and stream on/off. Important symbols are `rkisp1_csi_link_sensor()`, `rkisp1_csi_config()`, `rkisp1_csi_start()/stop()`, `rkisp1_csi_isr()`, and the subdev pad/video ops.

Dependencies/integration: uses `rkisp1_mbus_info` for dt/bus-width lookup, `phy-mipi-dphy` for lane timing, async-sensor bookkeeping from `rkisp1-dev.c`, and forwards streaming to the remote sensor subdev. Risks/study notes: only CSI-2 DPHY sources are accepted on this path, DPHY errctrl IRQs are dynamically masked/unmasked to avoid interrupt storms, and source format is forced to mirror sink format.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.h`
Purpose: declares CSI init/cleanup, registration, and sensor-linking helpers for the `rkisp1` driver. Important symbols are `rkisp1_csi_{init,cleanup,register,unregister,link_sensor}`.

Dependencies/integration: used by `rkisp1-dev.c` to optionally enable the internal CSI block on featureful SoCs. Study note: no data structures are exposed here beyond forward declarations, keeping CSI internals private.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-debug.c`
Purpose: debugfs support for `rkisp1`, exposing counters and register dumps plus a sampled input-status histogram. Important symbols are `rkisp1_debug_dump_regs()`, the per-view `*_show` functions created with `DEFINE_SHOW_ATTRIBUTE`, and `rkisp1_debug_{init,cleanup}`.

Dependencies/integration: optional under `CONFIG_DEBUG_FS`, depends on runtime PM to safely read registers only while powered, and publishes counters stored in `struct rkisp1_debug`. Risks/study notes: `input_status` performs 10,000 one-microsecond samples in a debugfs read path, so it is explicitly diagnostic and potentially intrusive.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-dev.c`
Purpose: top-level `rkisp1` platform driver: SoC capability tables, IRQ topology, async sensor discovery, entity registration/link creation, clock/PM-domain setup, probe/remove, and runtime PM. Important symbols are `struct rkisp1_info`, the SoC-specific `*_isp_info` tables, `rkisp1_probe()`, `rkisp1_entities_register()`, `rkisp1_subdev_notifier_register()`, and `rkisp1_runtime_{suspend,resume}`.

Dependencies/integration: orchestrates CSI/ISP/resizer/capture/stats/params blocks, DT endpoint parsing, media graph creation, and optional i.MX8MP gasket handling. Risks/study notes: interrupt routing differs per SoC (`isrs[]` may map multiple logical lines onto one shared IRQ), optional `pclk` handling preserves i.MX8MP DT compatibility, and notifier parsing treats port 0 as CSI-2 and port 1 as parallel/BT656.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-isp.c`
Purpose: implements the `rkisp1` ISP subdevice and virtual routing logic: gasket control on i.MX8MP, CIF/ISP path configuration, crop/format state, stream on/off, frame-sync events, and ISP IRQ handling. Important symbols are `rkisp1_config_{isp,path,ism,cif}()`, `rkisp1_isp_{start,stop,s_stream}`, the sink/source crop/format setters, and `rkisp1_isp_isr()`/`rkisp1_isp_sof()`.

Dependencies/integration: consumes `rkisp1-common` format metadata, coordinates with params/stats capture, calls into the upstream source subdev (sensor or CSI), and drives downstream resizer/capture expectations through source-pad state. Risks/study notes: sink/source media-bus codes are constrained by pixel-encoding rules, crop alignment is enforced to even widths/left offsets, Bayer-to-YUV conversion affects quantization defaults and params setup, and IRQ ordering matters because `FRAME` and `V_START` can co-occur and are explicitly de-skewed.
