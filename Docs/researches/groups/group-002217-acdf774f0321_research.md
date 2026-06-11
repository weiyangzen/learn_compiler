## `sources/bpf-next/drivers/media/platform/sunxi/Kconfig`
Purpose: top-level Kconfig aggregator for Allwinner/Sunxi media platform drivers. It exposes no symbols itself; it only `source`s per-block Kconfig files for `sun4i-csi`, `sun6i-csi`, `sun6i-mipi-csi2`, `sun8i-a83t-mipi-csi2`, `sun8i-di`, and `sun8i-rotate`. Integration role is menu composition only; study note: feature enablement and dependency rules live entirely in the included child Kconfigs.

## `sources/bpf-next/drivers/media/platform/sunxi/Makefile`
Purpose: top-level build aggregator for Sunxi media subdirectories. `obj-y += .../` always descends into each listed subdir, with actual object inclusion controlled inside each child Makefile via `CONFIG_*`. Risk/study note: build reachability is split across this file and child `obj-$(CONFIG_...)` rules.

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/Kconfig`
Defines `CONFIG_VIDEO_SUN4I_CSI` for the Allwinner A10 CSI capture block as a tristate module `sun4i_csi`. Important dependencies are V4L platform drivers, `VIDEO_DEV`, clocks, reset, DMA, and `ARCH_SUNXI || COMPILE_TEST`; it selects media controller, subdev API, vb2 DMA-contig, and firmware-node parsing. Integration role: enables a legacy parallel-sensor capture path; study note: hard dependency set implies this driver is tightly coupled to media graph/VB2 infrastructure.

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/Makefile`
Builds the `sun4i-csi.o` composite from `sun4i_csi.o`, `sun4i_dma.o`, and `sun4i_v4l2.o`, gated by `CONFIG_VIDEO_SUN4I_CSI`. This cleanly separates probe/core, DMA/VB2 flow, and V4L2/media-node handling. Study note: object split matches runtime layering.

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.c`
Core platform driver for the Sun4i CSI bridge/capture block. Important symbols: `sun4i_csi_traits` differentiates SoC variants, async notifier callbacks bind upstream subdevs and create immutable media links, `sun4i_csi_probe` acquires MMIO/IRQ/clocks/reset and initializes both a local bridge subdev and a sink video entity, and runtime PM toggles clocks/reset plus writes `CSI_EN_REG`. Dependencies: platform bus, OF match data, V4L2 async/media graph, `sun4i_csi_dma_register`, and `sun4i_csi_v4l2_register`. Risks: runtime PM resume unconditionally touches `isp_clk` even though `has_isp` can be false, and `sun4i_csi_video_link_validate` is stubbed with `dev_warn_once`, so graph validation is weak. Study note: driver structure is “local bridge subdev + video node + upstream sensor subdev”.

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.h`
Shared register map, format model, and main device state for Sun4i CSI. Important content: register offsets/bitfield macros, `enum csi_input/output/...`, pad indices, `struct sun4i_csi_format`, and `struct sun4i_csi` carrying clocks, MMIO, scratch/current buffers, media/V4L2 objects, notifier, locks, and VB2 queue state. Dependencies are Linux media core and VB2 types. Study note: this header is the ABI between `sun4i_csi.c`, DMA code, and V4L2 code; risks center on register semantics and multi-plane bookkeeping.

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_dma.c`
Implements VB2 queueing, scratch-buffer fallback, IRQ-driven double-buffer flipping, and V4L2 device registration for Sun4i CSI capture. Important symbols: `sun4i_csi_buffer_fill_slot/all`, `sun4i_csi_start_streaming`, `sun4i_csi_irq`, and `sun4i_csi_dma_register`; it allocates a coherent scratch buffer when the queue underruns, programs per-plane DMA addresses, and marks completed buffers with sequence/timestamp. Dependencies: VB2 DMA-contig, V4L2 queue ops, hardware buffer/interrupt registers, and the upstream subdev `s_stream` call. Risks: startup error paths are subtle, scratch-buffer use hides underruns instead of surfacing them, and width programming uses `fmt.width * 2`, which is format-specific and worth cross-checking against hardware docs.

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_v4l2.c`
Implements user-facing V4L2 ioctls, file operations, supported formats, and local subdev pad-format handling for Sun4i CSI. Important symbols: single supported format table entry (`MEDIA_BUS_FMT_YUYV8_2X8` to `V4L2_PIX_FMT_YUV420M`), `_sun4i_csi_try_fmt`, capture ioctls, open/release with runtime PM and pipeline PM, and pad ops for the bridge subdev. Dependencies: V4L2 MC helpers, VB2 FOP/ioctl helpers, and the shared `sun4i_csi` state. Risks: format support is intentionally minimal, `s_fmt` does not check `vb2_is_busy`, and sink/source pad format propagation is very loose. Study note: this file defines the effective userspace API surface.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/Kconfig`
Defines `CONFIG_VIDEO_SUN6I_CSI` for newer Allwinner CSI hardware, as module support for A31/A83T/H3/V3/V3s/A64-style CSI. Dependencies add runtime PM and `REGMAP_MMIO`, and selected features are media controller, subdev API, vb2 DMA-contig, and firmware-node parsing. Integration role: enables the more modular bridge/capture split used by the Sun6i driver family.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/Makefile`
Builds `sun6i-csi.o` from `sun6i_csi.o`, `sun6i_csi_bridge.o`, and `sun6i_csi_capture.o`, gated by `CONFIG_VIDEO_SUN6I_CSI`. The object split reflects probe/resource logic, media-bridge logic, and capture/video-node logic. Study note: unlike Sun4i, this driver is explicitly decomposed around media graph roles.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.c`
Top-level Sun6i CSI platform driver. Important symbols: `sun6i_csi_isp_detect/complete` for optional ISP integration, `sun6i_csi_v4l2_setup/cleanup` for standalone media/V4L2 registration, `sun6i_csi_interrupt` for overflow/frame/sync handling, runtime PM suspend/resume, and resource setup with regmap, exclusive mod clock rate, shared reset, IRQ, and PM. Dependencies: bridge/capture modules, regmap-backed register access, OF variants with per-SoC mod clock rates, and optionally `CONFIG_VIDEO_SUN6I_ISP`. Risks: interrupt recovery resets CSI on overflow but leaves higher-level state coordination to capture logic; behavior differs materially depending on whether an ISP graph endpoint exists. Study note: main architectural split is “standalone CSI” versus “CSI feeding ISP-owned media/V4L2 topology”.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.h`
Declares common Sun6i CSI types and top-level device state. Important symbols: port indices (`PARALLEL`, `MIPI_CSI2`, `ISP`), `sun6i_csi_device` embedding standalone V4L2/media objects plus `bridge` and `capture` substructures, and `sun6i_csi_variant` for fixed mod clock rates. Dependencies: bridge and capture headers. Study note: this header makes the driver composition explicit and shows that capture/bridge share one regmap/clock/reset owner.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.c`
Implements the Sun6i CSI bridge subdevice between external source entities and the capture node. Important symbols: large `sun6i_csi_bridge_formats[]` mapping mbus codes to CSI input modes/YUV sequences, hardware configuration helpers for parallel and MIPI CSI-2 inputs, `sun6i_csi_bridge_s_stream`, and async notifier logic that binds remote sources and creates links. Dependencies: regmap register programming, endpoint parsing, media graph link creation, capture-side helpers for output format selection, and optional ISP-owned V4L2/media devices. Risks: duplicate mbus entries exist for some UYVY codes, unsupported bus widths/types degrade to warnings, and source selection prefers parallel over MIPI when both exist. Study note: this file is the format/polarity translation layer from media-bus semantics into CSI register fields.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.h`
Bridge-side declarations for Sun6i CSI. Important symbols: pad indices, `sun6i_csi_bridge_format`, `sun6i_csi_bridge_source`, notifier wrapper struct, and `sun6i_csi_bridge` state carrying subdev, pads, parsed endpoints, source bindings, and mbus format lock. Integration role: shared contract between core, bridge implementation, and capture validation. Study note: two possible sources are modeled explicitly: parallel and MIPI CSI-2.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.c`
Implements the Sun6i capture video node, supported pixel formats, register configuration, VB2 queueing, and media-link validation. Important symbols: `sun6i_csi_capture_formats[]` and `..._matches[]`, `sun6i_csi_capture_configure`, state machine (`pending/current/complete`) updated by VSYNC and frame-done interrupts, queue ops, V4L2 ioctls/FOPs, and `sun6i_csi_capture_link_validate` enforcing no scaling/cropping and input/output format compatibility. Dependencies: bridge helpers, regmap, V4L2 format metadata, VB2 DMA-contig, media controller. Risks: queue is single-plane at VB2 level while some formats imply internal multi-plane layout packed into one allocation; JPEG and tiled NV12 special-casing deserve careful validation. Study note: synchronization is split between FD incrementing `sequence` and VSYNC swapping buffers.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.h`
Capture-side declarations for Sun6i CSI. Important content: format metadata, exact pixelformat/mbus match table entries, `sun6i_csi_capture_state` with queued/pending/current/complete buffers and streaming/setup flags, and `sun6i_csi_capture` containing video device, queue, lock, pad, and current format. Study note: `#undef current` avoids macro collision with the `current` field name, which signals kernel-namespace friction.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_reg.h`
Register and bitfield definitions for Sun6i CSI hardware. It covers interface config, channel config, interrupt bits, FIFO addresses, sizes, and both raw/YUV input/output format encodings. Integration role: ABI layer for regmap writes in both bridge and capture code. Study note: comments note inverted positive/negative and frame/field definitions in vendor material, a key risk when auditing register programming.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/Kconfig`
Defines `CONFIG_VIDEO_SUN6I_MIPI_CSI2` for the A31/V3/V3s MIPI CSI-2 receiver, depending on Sun6i MIPI D-PHY support plus clocks/reset/PM. It selects media controller, subdev API, firmware-node parsing, generic MIPI D-PHY, and regmap MMIO. Integration role: bridge-only block feeding downstream CSI.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/Makefile`
Builds `sun6i-mipi-csi2.o` from `sun6i_mipi_csi2.o` under `CONFIG_VIDEO_SUN6I_MIPI_CSI2`. Single-file implementation means probe, bridge logic, PM, and streaming control all live together. Study note: unlike A83T, D-PHY is external and not built here.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2.c`
Implements the A31-style MIPI CSI-2 bridge subdevice. Important symbols: format table for RAW8/RAW10 Bayer mbus codes, controller `configure/enable/disable`, `s_stream` that gets sensor pixel rate, computes D-PHY timing, configures and powers the PHY, and async notifier/bridge setup for a single upstream sensor. Dependencies: generic PHY MIPI D-PHY helpers, runtime PM, regmap MMIO clocked by `"bus"`, and V4L2 async/media graph. Risks: only VC0 is supported, there is no explicit interrupt/error handling path here, and runtime cleanup calls `phy_exit` though initialization is done on a devm-managed object. Study note: the controller is modeled purely as a subdev bridge with one sink and one source pad.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2.h`
Declares format, bridge, and device state for the Sun6i MIPI CSI-2 block. Important symbols: pad indices, `sun6i_mipi_csi2_format`, bridge state with parsed endpoint and bound source subdev, and device resources `regmap`, `clock_mod`, `reset`, `dphy`. Integration role: shared state for bridge logic and PM/resource setup.

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2_reg.h`
Register definitions for the Sun6i MIPI CSI-2 receiver, including control/config, virtual-channel/data-type routing, interrupt enable/pending bits, and per-channel register spacing. Integration role: hardware ABI for controller setup in `sun6i_mipi_csi2.c`. Study note: many interrupt/status definitions are present but not actively used in the visible driver logic.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/Kconfig`
Defines `CONFIG_VIDEO_SUN8I_A83T_MIPI_CSI2` for the A83T integrated MIPI CSI-2 controller and D-PHY. Dependencies are clocks/reset/PM plus media controller, subdev API, V4L2 fwnode, regmap MMIO, generic PHY, and generic MIPI D-PHY. Integration role: newer MIPI bridge variant with in-driver PHY provider.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/Makefile`
Builds the composite `sun8i-a83t-mipi-csi2.o` from `sun8i_a83t_mipi_csi2.o` and `sun8i_a83t_dphy.o`. The split separates PHY-provider behavior from CSI-2 controller/subdev logic. Study note: this is the main structural difference from the Sun6i MIPI receiver.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_dphy.c`
Implements a minimal PHY provider for the A83T internal D-PHY. Important symbols: `sun8i_a83t_dphy_configure` delegates to generic D-PHY option validation, `power_on/off` write a small set of control/analog registers, and `sun8i_a83t_dphy_register` creates the PHY and registers an OF provider. Dependencies: regmap-backed parent device resources and PHY framework. Risks: power programming uses fixed magic analog values with no lane/timing-dependent tuning, so behavior depends heavily on controller-side defaults.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_dphy.h`
Provides A83T D-PHY register offsets/bitfields and the registration prototype. Important content is the control/status/analog register encoding plus `SUN8I_A83T_DPHY_CTRL_INIT_VALUE`, which pairs with controller initialization. Study note: the PHY and controller share one MMIO region through the parent device.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2.c`
Implements the A83T CSI-2 bridge/controller subdevice. Important symbols: RAW8/RAW10 Bayer format table, `sun8i_a83t_mipi_csi2_init` applying multiple BSP-derived magic initial values including reserved “hardware lock” registers, controller `configure/enable/disable`, `s_stream` with pixel-rate-driven D-PHY configuration, notifier-based sensor binding, and PM enabling `mod`, `mipi`, and `misc` clocks before reinitialization. Dependencies: internal D-PHY provider, regmap MMIO, runtime PM, V4L2 async/media graph. Risks: heavy reliance on undocumented magic values, only VC0 is used, and cleanup calls `phy_exit` even though the PHY is locally created rather than explicitly initialized here. Study note: this driver is very close to the Sun6i MIPI receiver logically, but hardware bring-up is more stateful and opaque.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2.h`
Declares A83T CSI-2 format, bridge, and device state. Important symbols mirror the Sun6i MIPI header but add `clock_mipi` and `clock_misc` for the integrated block. Integration role: shared contract for controller, bridge setup, and D-PHY helper code.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2_reg.h`
Register definitions for the A83T CSI-2 block, including init magic values, reserved/hardware-lock registers, interrupt status/masks, and configuration/VCDT routing fields. Integration role: hardware ABI for controller init/configure paths. Study note: presence of many unused interrupt definitions suggests error reporting/debug capability not yet wired up in the visible driver.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/Kconfig`
Defines `CONFIG_VIDEO_SUN8I_DEINTERLACE` for the Sun8i deinterlacer/scaler mem2mem engine. Dependencies require mem2mem V4L2 drivers, clocks/reset/OF/PM, and it selects VB2 DMA-contig plus `V4L2_MEM2MEM_DEV`. Integration role: standalone mem2mem processing node, not part of a media graph pipeline.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/Makefile`
Builds the single object `sun8i-di.o` under `CONFIG_VIDEO_SUN8I_DEINTERLACE`. All logic is concentrated in one file. Study note: there is no helper file split despite significant hardware programming.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/sun8i-di.c`
Implements the mem2mem deinterlace/scaler driver. Important symbols: `deinterlace_device_run` programs all hardware registers for source/destination/previous-field buffers and neutral scaler coefficients, `deinterlace_irq` manages two-field output sequencing and previous-frame retention, format ioctls only allow `NV12`/`NV21`, and streaming setup allocates two coherent flag buffers plus runtime-PM enables the hardware. Dependencies: V4L2 mem2mem core, VB2 DMA-contig, IRQ-driven completion, clocks/reset/runtime PM. Risks: destination readiness requires two dst buffers per source, `addr` for previous frame is only initialized if `ctx->prev` exists, and hardware programming assumes contiguous Y and UV planes within a single vb2 plane allocation. Study note: this driver uses field-by-field stateful processing rather than one-buffer-in/one-buffer-out stateless mem2mem.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/sun8i-di.h`
Declares deinterlacer registers, format limits, and per-context/device state. Important symbols: register offsets/bitfields for input/output formats, thresholds, scaler coefficients, and `struct deinterlace_ctx` tracking source/destination formats, flag buffers, previous source buffer, field order, and aborting state. Integration role: shared ABI for the one-file driver and a compact description of hardware capabilities. Study note: max dimensions and YUV420-only format macros encode a narrow hardware/userspace contract.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/Kconfig`
Defines `CONFIG_VIDEO_SUN8I_ROTATE` for the Allwinner DE2 rotation mem2mem unit. Dependencies match the deinterlacer pattern: V4L mem2mem, clocks/reset/OF/PM, VB2 DMA-contig, and mem2mem device core. Integration role: standalone transform engine exposed as a V4L2 mem2mem node.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/Makefile`
Builds `sun8i-rotate.o` from `sun8i_rotate.o` and `sun8i_formats.o`. The split separates format catalog/lookup from driver execution and ioctl logic. Study note: userspace-visible format policy is centralized in `sun8i_formats.c`.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i-formats.h`
Declares rotation format metadata and helpers. Important symbols: `ROTATE_FLAG_YUV`, `ROTATE_FLAG_OUTPUT`, `struct rotate_format` with per-plane bpp/subsampling/flags, and lookup/enumeration prototypes. Integration role: format ABI shared by ioctl handling and hardware programming. Study note: capture/output asymmetry is represented by flags, not separate tables.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i-rotate.h`
Provides register definitions, supported hardware format IDs, size limits, and context/device state for the rotate engine. Important symbols: `ROTATE_GLB_CTL_*`, address/pitch registers, format IDs, `rotate_ctx` with flip/rotation controls, and `rotate_dev` with V4L2 mem2mem plus clock/reset resources. Study note: only low 32-bit DMA address registers are effectively used in the implementation.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i_formats.c`
Defines the supported V4L2-to-hardware format table and enumeration helpers for the rotate engine. Important content: broad RGB and YUV support, per-format plane counts and subsampling, and `ROTATE_FLAG_OUTPUT` filtering in `rotate_enum_fmt` so not every input format is allowed on capture buffers. Risks/study note: comments explicitly note unsupported hardware formats left out of the table, and output YUV is normalized to a smaller set than input support.

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i_rotate.c`
Implements the rotate mem2mem driver. Important symbols: `rotate_device_run` configures global mode/flip/rotation, derives per-plane addresses and pitches with `rotate_calc_addr_pitch`, and starts the job; ioctls manage format negotiation with automatic capture-format derivation from source plus rotation angle; controls expose `HFLIP`, `VFLIP`, and `ROTATE`; runtime PM gates clocks/reset. Dependencies: V4L2 mem2mem core, control framework, format table helper, VB2 DMA-contig, IRQ completion. Risks: `rotate_open` calls `rotate_set_cap_format` before `ctx->dev` is assigned, output uses only low address registers (`ADDRH*` forced to zero), and `rotate_set_cap_format` may reject capture changes once the queue is busy. Study note: capture format is partly synthetic, especially for YUV input where output is forced to `V4L2_PIX_FMT_YUV420`.

## `sources/bpf-next/drivers/media/platform/synopsys/Kconfig`
Purpose: Synopsys media-driver menu definitions for this subset. It includes `hdmirx/Kconfig` and defines `CONFIG_VIDEO_DW_MIPI_CSI2RX` for the Synopsys DesignWare CSI-2 receiver, with Rockchip/COMPILE_TEST scope, media/subdev/fwnode selects, and generic MIPI D-PHY dependency. Study note: only configuration/build hooks are visible here; no implementation is included in the prompt.

## `sources/bpf-next/drivers/media/platform/synopsys/Makefile`
Top-level build file for Synopsys media platform drivers. It always descends into `hdmirx/` and conditionally links `dw-mipi-csi2rx.o` when `CONFIG_VIDEO_DW_MIPI_CSI2RX` is enabled. Integration role is purely build-time composition; no runtime behavior is visible in this file.
