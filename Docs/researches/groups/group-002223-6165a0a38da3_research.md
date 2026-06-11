## `sources/bpf-next/drivers/media/platform/ti/vpe/vip.c`
- Purpose: TI VIP capture driver exposing V4L2 capture nodes per discovered subdevice/port; it owns parser/scaler/CSC/VPDMA programming, vb2 queueing, async subdev binding, and slice/port-level resource arbitration.
- Important symbols/configuration: `vip_formats[]` maps V4L2 fourcc + media-bus code to `vpdma_*_fmts`; `srce_info[]` maps logical stream sources to raw VPDMA channels; `vip_mmr_adb` is the shadow-register payload used for scaler/CSC config descriptors; `FLAG_*` and `VIP_*_DATA_SELECT` drive datapath routing.
- Dependencies/integration: heavy use of V4L2 core (`v4l2_subdev_call`, async notifier, vb2), TI helper blocks from `vip.h`/`vpdma.h`/`sc.h`/`csc.h`, runtime PM, DT graph endpoints, and syscon/regmap for pixel-clock inversion; probe waits for VPDMA firmware callback before creating ports/streams.
- Risks/study notes: format negotiation is tightly coupled to downstream hardware availability (`allocate_scaler`, `allocate_csc`) and bus type; RAW8 is handled by pretending to use YUV422 and halving parser/DMA width, so size math is easy to break; overflow recovery is elaborate and stateful (`vip_overflow_recovery_work`); `fourcc_to_str()` uses a static buffer, fine for debug but not reentrant-safe.

## `sources/bpf-next/drivers/media/platform/ti/vpe/vip.h`
- Purpose: shared ABI/header for the VIP capture driver, defining driver state objects, format metadata, stream/port/slice topology, hardware enums, and the VIP register map.
- Important symbols/configuration: `struct vip_shared`, `vip_dev`, `vip_port`, and `vip_stream` show ownership boundaries; `enum vip_csc_state` and `VIP_NOT_ASSIGNED` encode shared CSC/scaler arbitration; `VIP_MAX_ACTIVE_FMT`, `VIP_CAP_STREAMS_PER_PORT`, and `VPDMA_FIRMWARE` are key sizing/build constants.
- Dependencies/integration: includes V4L2/vb2 async-media headers plus TI local helpers `vpdma.h`, `vpdma_priv.h`, `sc.h`, and `csc.h`; register/mask definitions are consumed directly by `vip.c` for parser, CSC, scaler, interrupt, and clock programming.
- Risks/study notes: this header effectively defines the driver’s internal ABI, so structure/layout changes ripple through descriptor-building code; several fields are raw integers/flags rather than typed enums, so call sites must preserve invariants manually.

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpdma.c`
- Purpose: reusable VPDMA helper library for TI media blocks; it defines data-format tables, descriptor-list allocation/submission, DMA buffer mapping, interrupt/list helpers, client register helpers, and asynchronous firmware loading.
- Important symbols/configuration: exported format tables `vpdma_yuv_fmts[]`, `vpdma_rgb_fmts[]`, `vpdma_raw_fmts[]`, `vpdma_misc_fmts[]`; descriptor constructors like `vpdma_add_*dtd/cfd/ctd`; list lifecycle helpers `vpdma_create_desc_list`, `vpdma_submit_descs`, `vpdma_list_cleanup`; firmware entrypoint `vpdma_load_firmware()`.
- Dependencies/integration: both VIP and VPE consume this API; it depends on `vpdma_priv.h` bitfield helpers and Linux DMA/firmware/platform APIs; it also reaches into client CSTAT registers to set line mode and frame-start source.
- Risks/study notes: `vpdma_update_dma_addr()` unmaps/remaps the whole list buffer on each update, so caller sequencing matters; `vpdma_hwlist_release()` assigns `priv = vpdma->hwlist_priv` instead of `vpdma->hwlist_priv[list_num]`, which looks like a visible bug; descriptor alignment is only WARNed, not enforced by allocator logic.

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpdma.h`
- Purpose: public interface for the VPDMA helper layer, exposing buffer/list structs, format enums, channel enums, descriptor helper prototypes, and the MMR-ADB header macro used by VIP/VPE.
- Important symbols/configuration: `struct vpdma_buf`, `struct vpdma_desc_list`, `struct vpdma_data`, `struct vpdma_data_format`; alignment/size rules (`VPDMA_DESC_ALIGN`, `VPDMA_STRIDE_ALIGN`, `VPDMA_MAX_STRIDE`); exported channel offsets used by VIP (`VIP_CHAN_*_OFFSET`).
- Dependencies/integration: callers use this header to allocate descriptor memory, emit config/data/control descriptors, manage hardware list slots, and set client attributes; the macro `VPDMA_SET_MMR_ADB_HDR` is the bridge from driver-local ADB structs to hardware payload layout.
- Risks/study notes: the interface is intentionally low-level and trusts callers with raw list numbers, raw channels, and buffer mapping state; many APIs assume exact descriptor sizing/alignment prepared by the caller, so misuse will fail late at runtime.

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpdma_priv.h`
- Purpose: private register map and descriptor wire-format definitions for VPDMA, including packet structs (`vpdma_dtd`, `vpdma_cfd`, `vpdma_ctd`) and all bitfield pack/unpack helpers.
- Important symbols/configuration: register offsets for list control, interrupts, max-size registers, and VIP/VPE client CSTAT space; data-type constants (`DATA_TYPE_*`) encode the hardware’s byte-order expectations; inline helpers like `dtd_pkt_ctl`, `cfd_pkt_payload_len`, and `ctd_type_source_ctl` are the real serialization ABI.
- Dependencies/integration: `vpdma.c` builds all descriptors through these helpers, while VIP/VPE rely on the resulting packet formats indirectly; channel-number constants connect VIP/VPE logical ports to VPDMA hardware channels.
- Risks/study notes: this file is hardware-contract critical, so even small mask/shift mistakes corrupt DMA programming; RAW formats are intentionally aliased onto `DATA_TYPE_CBY422`, which is subtle but central to VIP RAW capture behavior.

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpe.c`
- Purpose: TI VPE mem2mem driver exposing a V4L2 M2M node that uses VPDMA + DEI + scaler + CSC for colorspace conversion, scaling, and optional deinterlacing.
- Important symbols/configuration: `vpe_formats[]` defines supported source/destination formats; `vpe_ctx` holds per-instance queues, retained source buffers, motion-vector buffers, descriptor state, and shadow MMR payloads; `device_run()` is the core job builder that emits config/data/control descriptors per transaction.
- Dependencies/integration: uses V4L2 mem2mem/vb2, TI `vpdma`, `sc`, `csc`, runtime PM, and VPE register definitions from `vpe_regs.h`; firmware callback `vpe_fw_cb()` registers the `/dev/video*` node after VPDMA becomes ready.
- Risks/study notes: deinterlacing is stateful and buffer-retaining (`src_vbs[0..2]`, MV ping-pong buffers, alternating field logic), making stop/error paths the most fragile area; size/stride validation is strict because VPDMA requires 16-byte line alignment; shadow-MMR reuse via DMA address comparison is an optimization worth tracing when debugging stale hardware state.

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpe_regs.h`
- Purpose: register/mask header for the VPE top block, chroma upsamplers, and deinterlacer.
- Important symbols/configuration: top-level interrupt/clock/reset fields, output-format routing fields (`VPE_CLK_FORMAT_SELECT`), upsampler coefficient fields (`VPE_US*`), and DEI configuration/status bits (`VPE_DEI_*`, `VPE_EDI_*`, `VPE_FMD_*`).
- Dependencies/integration: consumed almost entirely by `vpe.c` when building shadow MMR payloads and acknowledging interrupts; offsets are also embedded into ADB header setup for VPDMA config descriptors.
- Risks/study notes: the header is flat and macro-heavy, so namespace collisions are easy; repeated `VPE_EDI_LUT*` macro names across register groups rely on identical mask/shift values rather than distinct naming.

## `sources/bpf-next/drivers/media/platform/verisilicon/Kconfig`
- Purpose: Kconfig menu for Verisilicon platform media drivers in this subset, currently only the Hantro VPU family plus per-SoC feature toggles.
- Important symbols/configuration: root tristate `VIDEO_HANTRO`; feature toggle `VIDEO_HANTRO_HEVC_RFC`; per-platform booleans `VIDEO_HANTRO_IMX8M`, `VIDEO_HANTRO_SAMA5D4`, `VIDEO_HANTRO_ROCKCHIP`, `VIDEO_HANTRO_SUNXI`, `VIDEO_HANTRO_STM32MP25`.
- Dependencies/integration: selects V4L2 mem2mem/media-controller/vb2 helpers and gates platform object inclusion in the Makefile; most SoC options default `y` once `VIDEO_HANTRO` is enabled.
- Risks/study notes: HEVC RFC is explicitly opt-in because of bandwidth/memory tradeoffs; platform gating mixes architecture deps with `COMPILE_TEST`, so build coverage is broader than runtime support.

## `sources/bpf-next/drivers/media/platform/verisilicon/Makefile`
- Purpose: build composition for `hantro-vpu.o`, listing core codec/common objects and appending SoC-specific backends under Kconfig guards.
- Important symbols/configuration: unconditional core objects include driver glue, V4L2 layer, postproc, G1/G2 codec blocks, and codec helpers; `hantro-vpu-$(CONFIG_VIDEO_HANTRO_*)` appends backend objects per platform.
- Dependencies/integration: directly mirrors the Kconfig symbols from the same directory; the final module name is `hantro-vpu`.
- Risks/study notes: object ordering is explicit and relevant for link composition; adding new codec/platform support requires coordinated Kconfig and Makefile changes to avoid silently unbuilt sources.
