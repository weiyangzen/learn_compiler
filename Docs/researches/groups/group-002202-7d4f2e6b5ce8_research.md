## `sources/bpf-next/drivers/media/platform/renesas/rcar-csi2.c`
- Purpose: V4L2 subdevice driver for Renesas R-Car MIPI CSI-2 receivers across multiple SoC generations, handling PHY bring-up, lane configuration, DT parsing, async sensor binding, and media graph exposure toward VIN or ISP.
- Important symbols: `struct rcar_csi2` is the runtime state; `struct rcar_csi2_info` is the per-SoC ops/config table; `rcsi2_start_receiver_gen3()`, `rcsi2_start_receiver_v4h()`, and `rcsi2_start_receiver_v4m()` implement generation-specific startup; `rcsi2_calc_mbps()` derives PHY speed from remote link frequency; `rcsi2_parse_v4l2()` validates D-PHY/C-PHY lane topology from firmware.
- Configuration/data: the file is dominated by register definitions and SoC-specific lookup tables for PHY programming (`phtw_mbps_*`, `hsfreqrange_*`, `cphy_setting_table_r8a779g0`). `rcar_csi2_formats[]` maps media bus codes to CSI-2 datatypes and bits-per-pixel for fallback bandwidth calculation.
- Dependencies/integration: uses V4L2 async notifier, media controller pads/links, runtime PM, reset control, DT graph endpoints, and remote subdev `get_mbus_config` / stream enable ops. `use_isp` switches topology from 1 sink + 4 source pads (VIN routing) to 1 sink + 1 source pad (ISP).
- Integration role: this is the bridge between CSI-2 sensors and downstream Renesas blocks. It programs VC-to-output-channel selection (`VCDT/VCDT2`) for VIN-facing variants and handles lane/PHY mode selection for Gen3/Gen4 ISP-facing variants.
- Risks: much of the PHY setup is opaque “magic value” programming from datasheets; wrong Mbps/lane interpretation can silently misprogram the PHY. Restart-on-error in IRQ thread is coarse and assumes the upstream subdev can be re-enabled cleanly. Stream handling only accepts `source_streams_mask == 1`, so multi-stream CSI-2 support is intentionally absent.
- Study notes: trace the startup path from `rcsi2_enable_streams()` → `rcsi2_start()` → generation-specific receiver start. The `rcar_csi2_info` tables are the main dispatch point for SoC behavior.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-fcp.c`
- Purpose: tiny shared driver for the Renesas Frame Compression Processor, mainly exposing a reference-counted helper API for other media drivers.
- Important symbols: exported API is `rcar_fcp_get()`, `rcar_fcp_put()`, `rcar_fcp_enable()`, `rcar_fcp_disable()`, `rcar_fcp_soft_reset()`, and `rcar_fcp_get_device()`. `struct rcar_fcp_device` only stores device/base/list linkage.
- Configuration: only two registers matter here, `RCAR_FCP_REG_RST` and `RCAR_FCP_REG_STA`; soft reset writes `SOFTRST` then polls `STA_ACT` clear.
- Dependencies/integration: integrates through a global device list protected by `fcp_lock`; consumers locate an FCP instance by OF node and then use runtime PM helpers before memory access.
- Integration role: this is an infrastructure service for other Renesas media blocks, not a standalone V4L2 entity.
- Risks: global singleton list means ordering matters; missing FCP yields `-EPROBE_DEFER`. The API treats `NULL` FCP as no-op in enable/disable/reset, which is convenient but can hide missing wiring.
- Study notes: the driver is intentionally minimal; the public API surface is more important than probe/remove internals.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-isp/Kconfig`
- Purpose: build-time option for the R-Car ISP channel-selector subdriver.
- Important configuration: `CONFIG_VIDEO_RCAR_ISP` is tristate, depends on platform V4L2/media-controller support and OF, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `RESET_CONTROLLER`, and `V4L2_FWNODE`.
- Integration role: enables module `rcar-isp`, which provides the ISP subdevice used by Gen4 VIN/CSI pipelines.
- Risks: no hidden logic here; the key point is that the ISP is modeled as a V4L2 subdevice, not a capture node.
- Study notes: pair this with the Makefile and `csisp.c`; the Kconfig dependencies tell you the expected kernel subsystems involved.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-isp/Makefile`
- Purpose: builds the ISP module.
- Important configuration: `rcar-isp-objs = csisp.o`; `obj-$(CONFIG_VIDEO_RCAR_ISP) += rcar-isp.o`.
- Integration role: the ISP module is a single-object composite today.
- Risks: none beyond the fact that all ISP functionality is concentrated in `csisp.c`.
- Study notes: useful mainly to confirm code scope: there is no extra helper file in this directory subset.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-isp/csisp.c`
- Purpose: V4L2 subdevice driver for the Renesas ISP “channel selector” block, intentionally limited to routing/format-mode programming despite hardware having richer ISP capabilities.
- Important symbols: `struct rcar_isp` is device state; `rcar_isp_formats[]` maps media bus code to CSI-2 datatype and ISP processing mode; `risp_start()` powers the block, selects CSI input, configures channel selector tables, programs processing mode, and enables the upstream stream.
- Configuration/data: 1 sink pad plus 8 source pads (`RCAR_ISP_NUM_PADS`); DT parsing probes endpoint ID 0 or 1 to decide `csi_input`; all pads share the same propagated format.
- Dependencies/integration: depends on runtime PM, reset control, DT graph, V4L2 async notifier, and an upstream CSI-2 subdevice. Downstream, VIN instances link to ISP source pads immutably.
- Integration role: sits between CSI-2 and VIN on Gen4-style systems, effectively exposing 8 demuxed outputs from one sink while keeping upstream streaming single-stream.
- Risks: stream control also only accepts `source_streams_mask == 1`; the selector programs all four VCs with the same datatype and processing mode, so mixed-format routing is not represented. More advanced ISP features are explicitly unsupported.
- Study notes: the key behavior is in `risp_start()` and `risp_parse_dt()`. Compare its format table with the CSI-2 and VIN tables to see the intended compatible path.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/Kconfig`
- Purpose: build-time option for the Renesas VIN capture driver.
- Important configuration: `CONFIG_VIDEO_RCAR_VIN` is tristate, depends on platform V4L2/media-controller support and OF, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_FWNODE`.
- Integration role: enables module `rcar-vin`, the capture node for R-Car Gen2/Gen3 and RZ/G families.
- Risks: none in-file; the selected VB2 backend already signals DMA-contiguous capture design.
- Study notes: the dependency/select set matches what is used in `rcar-core.c`, `rcar-dma.c`, and `rcar-v4l2.c`.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/Makefile`
- Purpose: defines the VIN module object composition.
- Important configuration: `rcar-vin-objs = rcar-core.o rcar-dma.o rcar-v4l2.o`; `obj-$(CONFIG_VIDEO_RCAR_VIN) += rcar-vin.o`.
- Integration role: separates topology/probe logic, DMA/hardware programming, and V4L2 userspace interface into three compilation units.
- Risks: none directly; useful for mapping responsibilities before reading code.
- Study notes: `rcar-vin.h` is the shared contract across these three objects.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-core.c`
- Purpose: top-level VIN platform driver and media-topology coordinator, including group management, async binding, CSI/ISP routing setup, controls, and suspend/resume.
- Important symbols: `rvin_group_*()` manages a singleton media-device group for all VINs; `rvin_csi2_link_notify()` enforces Gen3 CSI routing constraints and writes CHSEL indirectly via the group master; `rvin_csi2_init()` and `rvin_isp_init()` choose pipeline style; `rcar_vin_probe()` builds each VIN instance.
- Configuration/data: per-SoC `struct rvin_info` tables define model, size limits, feature flags (`nv12`, `raw10`, `use_isp`), scaler hook, and routing tables (`struct rvin_group_route`). Gen3/Gen4 IDs come from DT property `renesas,id`; older models allocate IDs from an `ida`.
- Dependencies/integration: consumes V4L2 async notifier, media controller graph APIs, runtime PM, DT graph, and helper functions from `rcar-dma.c`/`rcar-v4l2.c`. It integrates with CSI-2 or ISP subdevices and creates the media-device-wide links once all VINs/subdevices are present.
- Integration role: this file is the topology brain. It knows which upstream entities exist, how master VINs control shared routing, and when the whole group is complete enough to register subdev nodes and video devices.
- Risks: the global singleton group allocator assumes only one system-wide group. Link changes are rejected while any entity is streaming, but the routing model is still subtle and table-driven. Errors in `routes` tables or `renesas,id` values directly break graph legality.
- Study notes: start with `rcar_vin_probe()`, then `rvin_group_get()`, `rvin_group_notifier_init()`, and either `rvin_csi2_setup_links()` or `rvin_isp_setup_links()`. The route tables encode most SoC-specific topology.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-dma.c`
- Purpose: VIN hardware programming, scaler/crop/composition logic, capture DMA slot management, interrupt handling, and VB2 streaming operations.
- Important symbols: `rvin_setup()` translates media-bus input plus requested pixel format into `VNMC/VNDMR/VNDMR2` programming; `rvin_capture_start()` / `rvin_capture_stop()` control hardware capture; `rvin_irq()` completes buffers and cycles 3 hardware slots; `rvin_start_streaming()` / `rvin_stop_streaming()` bridge VB2 and subdev streaming.
- Configuration/data: contains the full VIN register map and the large Gen2 scaler coefficient table. `HW_BUFFER_NUM` is 3 fixed hardware slots; scratch-buffer fallback keeps capture running when userspace underqueues.
- Dependencies/integration: depends on VB2 DMA-contig, V4L2 events, runtime PM, and upstream media subdevs. It calls back into `rvin_format_from_pixel()` and uses model flags/scaler hooks from `rvin_info`.
- Integration role: this is the execution core for frame capture. `rcar-core.c` builds topology; this file programs the engine and moves frames into userspace buffers.
- Risks: format validation is strict and cross-checks both bus code and userspace pixel format; unsupported scaling or field combinations fail at stream start. `rvin_start_streaming()` sets `vin->running = true` even if `rvin_capture_start()` fails, which is worth scrutiny. Scratch-buffer dropping avoids stalls but can hide throughput issues.
- Study notes: the most useful path is `vb2 start_streaming` → `rvin_start_streaming_vq()` → `rvin_start_streaming()` → `rvin_capture_start()` → `rvin_irq()`. For Gen3 routing, `rvin_set_channel_routing()` is the only place that writes `VNCSI_IFMD`.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-v4l2.c`
- Purpose: userspace-facing V4L2 video-node layer for VIN, covering format enumeration/validation, crop/compose controls, file operations, event subscription, and video-device registration.
- Important symbols: `rvin_formats[]` defines memory pixel formats; `rvin_format_from_pixel()` gates formats by SoC capability and channel ID; `rvin_format_align()` enforces width/alignment/size rules; `rvin_mc_validate_format()` validates the remote subdev format against requested capture format before streaming.
- Configuration/data: default capture format is YUYV 800x600 progressive SRGB. Selection ioctls expose crop and compose only when a scaler exists.
- Dependencies/integration: couples V4L2 ioctls/file ops to `rvin_dev` state, calls into media-controller pipeline power management, and forwards source events from upstream subdevs via `rvin_notify()`.
- Integration role: this is the policy layer seen by userspace. It converts between media-bus formats and capture pixel formats, owns default format state, and binds VB2/video-device ops to the lower-level DMA engine.
- Risks: format enumeration intentionally exposes conversion possibilities for YUV/RGB buses but raw paths are one-to-one only; misuse of crop/compose can fail due to hidden buffer-alignment requirements. `rvin_open()` acquires runtime PM before pipeline PM, so open/close ordering matters.
- Study notes: `rvin_mc_validate_format()` is the key correctness gate for start_streaming. Pair it with `rvin_setup()` in `rcar-dma.c` to understand which bus/pixel combinations are truly supported.

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-vin.h`
- Purpose: shared internal contract for the VIN driver split across core/DMA/V4L2 files.
- Important symbols: `struct rvin_dev` carries device, V4L2, queue, buffer, routing, format, crop/compose, and scaler state; `struct rvin_group` models the system-wide media group and remote-subdevice slots; `struct rvin_info` and `struct rvin_group_route` encode SoC capability/topology.
- Configuration/constants: `HW_BUFFER_NUM` is 3, `HW_BUFFER_MASK` is `0x7f` for address alignment, `RCAR_VIN_NUM` is 32. `RVIN_REMOTES_MAX` is derived from CSI and ISP enum maxima.
- Dependencies/integration: exposes prototypes for DMA/V4L2 helpers and scaler/routing utilities used across objects.
- Integration role: centralizes capability flags like `use_isp`, `nv12`, `raw10`, and the scaler callback hook that drive runtime behavior elsewhere.
- Risks: comments document several hardware assumptions, especially route semantics and alignment constraints; these are contractually important because multiple C files depend on them without revalidating.
- Study notes: read this first when navigating the VIN code; it explains the division between group topology, parallel input support, and per-device streaming state.

## `sources/bpf-next/drivers/media/platform/renesas/rcar_drif.c`
- Purpose: V4L2 SDR capture driver for the R-Car DRIF block, modeled as one SDR device backed by one or two internally bonded receive channels and an asynchronously bound tuner subdevice.
- Important symbols: `struct rcar_drif_sdr` is the SDR aggregate; `struct rcar_drif` is an internal hardware channel; `formats[]` defines supported SDR sample layouts; `rcar_drif_start_streaming()` allocates clocks/DMA/buffers and starts cyclic DMA; `rcar_drif_dma_complete()` merges per-channel hardware buffers into a userspace VB2 buffer.
- Configuration/data: register programming sets I2S-style receive defaults in `mdr1`; endpoint property `sync-active` adjusts sync polarity. Dual-channel mode uses bonded devices via DT properties `renesas,primary-bond` and `renesas,bonding`.
- Dependencies/integration: depends on DMAEngine cyclic transfers, clocks, VB2 vmalloc, V4L2 SDR ioctls, and a tuner subdevice connected by V4L2 async notifier. Tuner ioctls are proxied directly to the subdev.
- Integration role: captures digital radio sample streams, using the DRIF block as a receive-only transport and the tuner subdevice for RF control/state.
- Risks: only I2S mode is really exercised per file comment; suspend/resume is stubbed. Dual-channel synchronization relies on the external master and paired DMA completion logic; if one channel lags, buffer completion waits for both. Overflow handling marks buffers with `VB2_BUF_STATE_ERROR` but otherwise keeps streaming.
- Study notes: follow `rcar_drif_probe()` → bond handling → `rcar_drif_sdr_probe()` → notifier completion → SDR video registration. For runtime behavior, the central path is cyclic DMA callback aggregation in `rcar_drif_dma_complete()`.
