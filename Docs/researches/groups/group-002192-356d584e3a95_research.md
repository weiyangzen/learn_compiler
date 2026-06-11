## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/v4l2.c`
- **Purpose:** V4L2 mem2mem front-end for the Tegra VDE stateless H.264 decoder. It owns per-file context setup/teardown, V4L2 controls, queue ops, format negotiation, request validation/completion, and job dispatch into codec-specific `decode_run` / `decode_wait`.
- **Important symbols/config:** `ctrl_cfgs[]` exposes stateless H.264 controls and constrains decode mode/start code/profile/level; `tegra_qops` wires vb2 lifecycle; `tegra_v4l2_ioctl_ops` exposes format/stream/buffer ioctls; `tegra_queue_init()` switches between `vb2_dma_sg_memops` and `vb2_dma_contig_memops` depending on `vde->domain`.
- **Dependencies:** Heavily tied to `struct tegra_ctx`, `struct tegra_vde`, `struct tegra_coded_fmt_desc`, `tegra_vde_alloc_bo/free_bo`, dmabuf cache helpers, IOMMU helpers, and V4L2 m2m/request APIs. Visible format support is only coded H.264 slice input and decoded YUV420/YVU420 variants as provided by SoC tables.
- **Integration role:** Bridges userspace stateless decode requests to hardware execution. `tegra_device_run()` sets up request controls, calls the codec-specific runner, then either completes immediately on error or defers completion to `tegra_decode_complete()` on a workqueue.
- **Risks:** Buffer prep is hardware-specific and strict: output offsets must satisfy `BSEV_ALIGN`, capture offsets `FRAMEID_ALIGN`, coded bitstreams get mandatory zero-padding, and YVU420M swaps chroma DMA addresses manually. Format change semantics are subtle: coded format changes can reset capture format, dynamic resolution changes are allowed only when pixel format is unchanged and queues are not busy/streaming.
- **Study notes:** `tegra_buf_init()` is the key memory-path split between DMABUF, IOMMU-backed SG, and contiguous DMA. `tegra_s_coded_fmt()` is the key state-transition function. `tegra_open()` shows the driver’s default context initialization order.

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/vde.c`
- **Purpose:** Core Tegra VDE platform driver: resource discovery, PM/powergating, interrupt handling, DMA buffer object allocation, SoC capability tables, and registration of the V4L2 layer.
- **Important symbols/config:** `tegra_vde_alloc_bo()` / `tegra_vde_free_bo()` allocate hardware-visible buffers with SG/IOMMU support; `tegra_vde_isr()` completes decode jobs from the sync-token interrupt; `tegra_vde_probe()` maps all register blocks, clocks, resets, IRQ, IRAM pool, IOMMU, runtime PM, secure BO, and V4L2 device.
- **Dependencies:** Depends on Tegra-specific powergate helpers, runtime PM, reset/clk frameworks, genalloc IRAM, IOMMU helpers, and the V4L2 init/deinit functions from `v4l2.c`. H.264 execution hooks come from `tegra_vde_h264_decode_run/wait`.
- **Integration role:** Supplies the long-lived device object consumed by the V4L2 layer. The SoC tables (`tegra124_vde_soc`, `tegra114_vde_soc`, `tegra30_vde_soc`, `tegra20_vde_soc`) define coded/decoded format availability and reference-pic-marking capability.
- **Risks:** PM paths are delicate: system suspend locks `vde->lock` and relies on `pm_runtime_force_suspend/resume`; remove/shutdown intentionally keep power state safe for reboot/bootloader behavior. Tegra124 advertises H.264 coded support but no decoded formats in this file, so open/use behavior depends on how upper layers cope with `num_decoded_fmts == 0`.
- **Study notes:** Error unwinding in `probe()` is worth tracing because it shows ownership order: IRAM -> IOMMU -> runtime PM -> secure BO -> V4L2. The distinction between GENPD vs legacy Tegra powergate behavior is handled in runtime suspend/resume.

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/vde.h`
- **Purpose:** Shared ABI/internal definitions for the Tegra VDE driver: register/alignment constants, core device/context/buffer structures, and cross-file function declarations.
- **Important symbols/config:** Alignment constants `BSEV_ALIGN`, `FRAMEID_ALIGN`, `SXE_BUFFER`, `VDE_ATOM` encode hardware layout constraints; `struct tegra_coded_fmt_desc` abstracts codec-specific run/wait callbacks and decoded format lists; `struct tegra_vde`, `struct tegra_ctx`, and `struct tegra_m2m_buffer` are the key runtime objects.
- **Dependencies:** Pulls in V4L2 mem2mem, vb2 dma-contig/dma-sg, media device, IOVA, workqueue, completion, and DMA direction headers. Function declarations show the module split across V4L2, H.264 decode, IOMMU, and dmabuf-cache helpers.
- **Integration role:** Defines the contract between the platform core and V4L2 front-end. `frames[]` in `struct tegra_vde` suggests persistent DPB-style frame tracking for H.264, while `struct tegra_ctx_h264` caches pointers to request control payloads.
- **Risks:** Several fields are pointer-backed views into V4L2 control storage (`decode_params`, `sps`, `pps`), so lifetime depends on correct request/setup ordering. `struct tegra_ctx` uses a flexible array `ctrls[]`; callers must allocate it with the exact control count.
- **Study notes:** `vb_to_tegra_buf()` and `tegra_vde_reg_base_name()` are small but useful helpers when following buffer ownership and tracing MMIO access.

## `sources/bpf-next/drivers/media/platform/nxp/Kconfig`
- **Purpose:** Top-level Kconfig menu for NXP media platform drivers, grouping bridge/subdev drivers and mem2mem engines.
- **Important symbols/config:** Defines `VIDEO_IMX7_CSI`, `VIDEO_IMX8MQ_MIPI_CSI2`, `VIDEO_IMX_MIPI_CSIS`, `VIDEO_IMX_PXP`, and `VIDEO_MX2_EMMAPRP`; includes subordinate Kconfig files for `imx8-isi`, `dw100`, and `imx-jpeg`.
- **Dependencies:** Most entries depend on `VIDEO_DEV` plus SoC or `COMPILE_TEST`; mem2mem drivers additionally depend on `V4L_MEM2MEM_DRIVERS`. Several options select `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, or `V4L2_MEM2MEM_DEV`.
- **Integration role:** This file is the build-time switchboard deciding which NXP media blocks appear in the kernel configuration and which support libraries are pulled in automatically.
- **Risks:** Hidden integration expectations come from `select`: enabling a driver can silently pull media-controller and vb2 backends. `source` lines mean subtree options are mandatory parts of this menu layout.
- **Study notes:** The split between capture/bridge drivers and mem2mem drivers matches the code subset here: `imx-mipi-csis` is a subdev bridge, while `dw100` and `imx-jpeg` are mem2mem V4L2 devices.

## `sources/bpf-next/drivers/media/platform/nxp/Makefile`
- **Purpose:** Build manifest for NXP media platform drivers.
- **Important symbols/config:** Always descends into `dw100/`, `imx-jpeg/`, and `imx8-isi/` via `obj-y`; conditionally builds standalone objects for CSI bridges and mem2mem engines keyed off the Kconfig symbols.
- **Dependencies:** Tied directly to the symbols defined in the parent `Kconfig`.
- **Integration role:** Controls whether drivers are linked from subdirectories or single translation units.
- **Risks:** `obj-y += dw100/` and `obj-y += imx-jpeg/` mean the subdirectories are always visited, with actual object selection deferred to their local Makefiles.
- **Study notes:** This confirms `dw100` and `imx-jpeg` each build as a single module/object aggregate from their subtree-local Makefiles.

## `sources/bpf-next/drivers/media/platform/nxp/dw100/Kconfig`
- **Purpose:** Kconfig entry for the NXP i.MX DW100 dewarper mem2mem driver.
- **Important symbols/config:** `VIDEO_DW100` is tristate, depends on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_MXC || COMPILE_TEST`, and selects `MEDIA_CONTROLLER`, `V4L2_MEM2MEM_DEV`, and `VIDEOBUF2_DMA_CONTIG`.
- **Dependencies:** Confirms the driver is implemented as a V4L2 mem2mem engine using contiguous DMA buffers.
- **Integration role:** Build-time gate for the DW100 block.
- **Risks:** No extra feature toggles are exposed; all runtime behavior is compiled in behind one symbol.
- **Study notes:** Module name is documented as `dw100`, matching the local Makefile and driver name.

## `sources/bpf-next/drivers/media/platform/nxp/dw100/Makefile`
- **Purpose:** Local build rule for the DW100 driver.
- **Important symbols/config:** `obj-$(CONFIG_VIDEO_DW100) += dw100.o`.
- **Dependencies:** Controlled solely by `CONFIG_VIDEO_DW100`.
- **Integration role:** Builds the single-file driver implementation as `dw100`.
- **Risks:** None visible beyond the one-symbol gating.
- **Study notes:** Confirms there is no multi-object split; all substantive logic is in `dw100.c`.

## `sources/bpf-next/drivers/media/platform/nxp/dw100/dw100.c`
- **Purpose:** Complete V4L2 mem2mem driver for the NXP DW100 hardware dewarper. It handles formats, crop/ROI, a programmable dewarping vertex map control, DMA buffer queues, IRQ-driven job completion, debugfs, PM, and hardware programming.
- **Important symbols/config:** `formats[]` maps V4L2 fourccs to DW100 register encodings and UV-swap behavior; `controls[]` exposes `V4L2_CID_DW100_DEWARPING_16x16_VERTEX_MAP` as a dynamic U32 array; `dw100_qops`, `dw100_ioctl_ops`, and `dw100_m2m_ops` wire vb2/V4L2/job scheduling; `dw100_hw_*` helpers encode the full register programming sequence.
- **Dependencies:** Uses `dw100_regs.h`, vb2 dma-contig, V4L2 mem2mem and request control handling, runtime PM, bulk clocks, threaded IRQs, and `uapi/linux/dw100.h` for the control ID. Mapping storage uses coherent DMA memory, recreated at stream start.
- **Integration role:** Sits as a mem2mem video processor between output and capture queues; `dw100_device_run()` translates queued buffers plus current map/crop state into one hardware transaction and finishes it from IRQ thread context.
- **Risks:** Mapping lifetime/update semantics are easy to miss: map memory is allocated on stream start, copied from the control payload only when `user_map_is_dirty`, and dynamic updates require V4L2 requests for per-buffer changes. `dw100_start_streaming()` creates/destroys the map per queue start/stop, so failures bounce queued buffers back with `VB2_BUF_STATE_QUEUED`. Crop scaling logic in `dw100_s_selection()` preserves aspect ratio using UQ16.16 math and flag-dependent rounding.
- **Study notes:** Good entry points are `dw100_try_fmt()` for format constraints, `dw100_ctrl_dewarping_map_init()` for identity-map generation, and `dw100_device_run()` plus `dw100_irq_handler()` for the transaction lifecycle. One debug message in `dw100_create_mapping()` appears to print source width and destination height twice, so it is not a reliable stream-shape summary.

## `sources/bpf-next/drivers/media/platform/nxp/dw100/dw100_regs.h`
- **Purpose:** Register map and bitfield macros for the DW100 dewarper hardware.
- **Important symbols/config:** Defines control/status registers (`DW100_DEWARP_CTRL`, `DW100_MAP_LUT_*`, `DW100_SRC_IMG_*`, `DW100_DST_IMG_*`, `DW100_INTERRUPT_STATUS`, `DW100_BUS_CTRL`) and all field encoders/decoders needed by `dw100.c`.
- **Dependencies:** Consumed directly by the hardware-programming helpers in `dw100.c`.
- **Integration role:** Encodes the driver/hardware ABI at the register level, including address shifting by 4 bits for buffer/LUT base registers and packed width/height fields.
- **Risks:** Address and size macros truncate/shift values into hardware field widths; callers must guarantee alignment and size limits before programming. Interrupt status helpers mix raw bits, enable bits, and write-one-to-clear encoding in one register, so ordering matters.
- **Study notes:** The macros reveal important hardware assumptions: DMA addresses are 16-byte aligned, output size registers store sizes shifted right by 4, and interrupt “error status” is derived from bits 1..7.

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/Kconfig`
- **Purpose:** Kconfig entry for the i.MX8 JPEG encoder/decoder V4L2 mem2mem driver.
- **Important symbols/config:** `VIDEO_IMX8_JPEG` is tristate; depends on `V4L_MEM2MEM_DRIVERS`, `ARCH_MXC || COMPILE_TEST`, and `VIDEO_DEV`; selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `V4L2_JPEG_HELPER`.
- **Dependencies:** The `V4L2_JPEG_HELPER` select matches the heavy use of JPEG header parsing in the driver.
- **Integration role:** Build-time gate for the JPEG codec block.
- **Risks:** Single top-level symbol covers both encode and decode variants; mode selection is runtime/DT-driven, not Kconfig-split.
- **Study notes:** The help text calls out both encoder and decoder support on i.MX8 QXP/QM.

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/Makefile`
- **Purpose:** Local build rules for the i.MX JPEG driver.
- **Important symbols/config:** Aggregates `mxc-jpeg-hw.o` and `mxc-jpeg.o` into `mxc-jpeg-encdec.o`, enabled by `CONFIG_VIDEO_IMX8_JPEG`.
- **Dependencies:** Controlled by the Kconfig symbol above.
- **Integration role:** Splits low-level hardware helpers from the larger V4L2/core implementation.
- **Risks:** None visible; linkage is straightforward.
- **Study notes:** The final module/object name is `mxc-jpeg-encdec`.

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.c`
- **Purpose:** Low-level helper layer for programming the i.MX JPEG wrapper/CAST registers and dumping descriptor/register state for debugging.
- **Important symbols/config:** `print_descriptor_info()`, `print_cast_status()`, and `print_wrapper_info()` are debug helpers; `mxc_jpeg_enable_irq/disable_irq`, `mxc_jpeg_sw_reset`, encoder mode helpers, `mxc_jpeg_dec_mode_go`, endian/slot enable helpers, and descriptor field setters are the active programming API.
- **Dependencies:** Uses register definitions from `mxc-jpeg-hw.h` and the descriptor structure from `mxc-jpeg.h`.
- **Integration role:** Encapsulates raw register writes so the main driver can build descriptors and trigger encode/decode/config phases without open-coding wrapper offsets.
- **Risks:** Functions are intentionally thin and do little validation; callers must sequence config vs GO mode correctly and provide properly prepared descriptors. `mxc_jpeg_enable()` reads back from `reg` instead of `reg + GLB_CTRL`, relying on `GLB_CTRL == 0`.
- **Study notes:** The split between `*_mode_conf` and `*_mode_go` matters for older encoder hardware, while newer hardware uses descriptor fields filled by the main driver.

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.h`
- **Purpose:** Register map, field macros, image-format enum, and low-level helper declarations for the i.MX JPEG wrapper/CAST block.
- **Important symbols/config:** Defines wrapper registers (`GLB_CTRL`, `COM_STATUS`, buffer/image/stream registers), CAST status/control aliases, slot register layout via `MXC_SLOT_OFFSET()`, and `enum mxc_jpeg_image_format` values consumed in descriptors.
- **Dependencies:** Includes `mxc-jpeg.h`, so it sits between register-level helpers and the higher-level core structures.
- **Integration role:** Codifies the hardware-visible descriptor/register ABI used by both `mxc-jpeg-hw.c` and `mxc-jpeg.c`.
- **Risks:** Several fields are magic constants/macros rather than typed enums; misuse can silently program the wrong wrapper bits. Comments note some areas are “TBD”, especially IRQ field definitions.
- **Study notes:** `GLB_CTRL_CUR_VERSION()` is the visible hardware-version discriminator used later to pick encoder configuration strategy.

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg.c`
- **Purpose:** Main V4L2 mem2mem driver for i.MX8 JPEG encode/decode. It handles format tables, JPEG header parsing, source-change events, descriptor allocation/configuration, slot management, V4L2 controls/events/commands, PM-domain attachment, IRQ completion, and queue scheduling.
- **Important symbols/config:** `mxc_formats[]` is the central format capability table, including 8-bit and 12-bit raw formats plus JPEG; large static marker arrays build synthetic config streams for encoder setup and decoder default-DHT injection; `mxc_jpeg_parse()` uses `v4l2_jpeg_parse_header()` to derive capture format/resolution; `mxc_jpeg_config_dec_desc()` / `mxc_jpeg_config_enc_desc()` build hardware descriptors; `mxc_jpeg_m2m_ops` and `mxc_jpeg_qops` drive mem2mem execution.
- **Dependencies:** Relies on `mxc-jpeg-hw.*`, `mxc-jpeg.h`, V4L2 JPEG helper/parser APIs, V4L2 mem2mem, vb2 dma-contig, runtime PM, optional SRAM `gen_pool`, DT-selected mode (`nxp,imx8qxp-jpgdec` vs `...-jpgenc`), and optional multi-domain PM attachment.
- **Integration role:** Converts queued JPEG/raw buffers into hardware jobs. Decode mode is stateful around parsed headers and `V4L2_EVENT_SOURCE_CHANGE`; encode mode supports two hardware generations via `enc_cfg_ops` chosen from wrapper version.
- **Risks:** Many subtle state machines exist: delayed timeout cancellation, per-job slot ownership, EOS/draining semantics, source-change halting of decode scheduling, and dynamic capture-format restriction after header parse. Decode path may patch invalid JPEG component IDs in-place in the source buffer. Descriptor/config-stream allocation is global to the device’s single `slot_data`, so concurrency support is intentionally limited despite multiple opens. There is a suspicious type mismatch in `struct mxc_jpeg_slot_data`: `cfg_dec_size` is declared `dma_addr_t` but used as a byte size.
- **Study notes:** Best reading order is `mxc_jpeg_probe()` -> `mxc_jpeg_open()` -> queue ops -> `mxc_jpeg_device_run()` -> IRQ handler. For decode behavior, focus on `mxc_jpeg_parse()`, `mxc_jpeg_source_change()`, and `mxc_jpeg_dec_irq()`. For encode behavior, compare manual v0 config (`enter_config_mode` / `exit_config_mode`) against descriptor-based v1 setup.

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg.h`
- **Purpose:** Shared internal definitions for the i.MX JPEG driver: limits, format metadata, descriptor layout, queue/context/device structs, encoder-op abstraction, and on-wire JPEG marker structs used for patching config streams and parsed headers.
- **Important symbols/config:** `struct mxc_jpeg_fmt` models raw/JPEG capabilities including subsampling, plane counts, precision, and alignment; `struct mxc_jpeg_desc` is the packed hardware descriptor ABI; `struct mxc_jpeg_ctx`, `struct mxc_jpeg_slot_data`, and `struct mxc_jpeg_dev` define runtime ownership; constants such as `MXC_JPEG_MAX_WIDTH/HEIGHT`, `MAX_CFG_STREAM`, and `ADDR_ALIGNMENT` drive validation.
- **Dependencies:** Used by both the hardware-helper and main driver files; depends on V4L2 control/device/fh headers.
- **Integration role:** Establishes the core data model the driver operates on, especially the separation between queue-visible dimensions and hardware-adjusted aligned dimensions.
- **Risks:** `struct mxc_jpeg_slot_data` mixes DMA addresses, sizes, and CPU pointers; the `cfg_dec_size` type choice is odd and can obscure size-vs-address reasoning. The packed marker structs (`mxc_jpeg_sof`, `mxc_jpeg_sos`) are directly overlaid onto stream data, so endian fixups must remain exact.
- **Study notes:** The comments on `mxc_jpeg_fmt` and `mxc_jpeg_enc_ops` explain most of the main driver’s branching behavior.

## `sources/bpf-next/drivers/media/platform/nxp/imx-mipi-csis.c`
- **Purpose:** V4L2 subdevice driver for the Samsung/NXP CSIS MIPI CSI-2 receiver used on i.MX7/i.MX8. It handles format propagation, async sensor binding, CSI-2/D-PHY programming, interrupt/event accounting, debugfs, and runtime PM.
- **Important symbols/config:** Large register/bitfield block defines the hardware ABI; `mipi_csis_formats[]` maps mbus codes to output codes, CSI-2 data types, and sample widths; `mipi_csis_calculate_params()` derives `hs_settle`/`clk_settle` from upstream link frequency; `mipi_csis_subdev_ops`, notifier ops, and media entity ops implement subdev/media-controller integration.
- **Dependencies:** Depends on V4L2 subdev/media-controller frameworks, async notifier/fwnode parsing, MIPI CSI-2 helpers, bulk clocks, optional regulator/reset for v3.3 PHY, runtime PM, and upstream sensor link-frequency reporting.
- **Integration role:** Acts as a bridge entity with one sink and one source pad, translating sink media-bus formats into CSIS register programming and propagating stream control to the remote sensor subdev. Frame-start IRQs are converted into `V4L2_EVENT_FRAME_SYNC`.
- **Risks:** Format handling is intentionally non-transcoding; source format mirrors sink except for unpacking/output code differences. JPEG is forcibly mapped to CSI-2 RAW8 due to quad-pixel limitations, which is a hardware/workaround constraint rather than generic JPEG transport support. Parameter calculation fails if upstream link frequency is unavailable or lane rate falls outside 80 MHz to 1.5 GHz. The debug override fields are `u32` initialized to `UINT_MAX`; the `< 0xff` / `< 4` checks are deliberate sentinels.
- **Study notes:** Trace stream bring-up through `mipi_csis_s_stream()` -> `mipi_csis_calculate_params()` -> `mipi_csis_start_stream()`. Async graph binding in `mipi_csis_async_register()` is important for understanding how the remote sensor pad becomes `csis->source`.
