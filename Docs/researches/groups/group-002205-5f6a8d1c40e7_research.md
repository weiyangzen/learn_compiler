## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_pipe.c`
Core VSP1 pipeline logic: it defines the master `vsp1_format_info` tables, format lookup/enumeration, colorspace normalization, pipeline state transitions, frame-end handling, alpha propagation to UDS, and the backward partition-walk algorithm used for sliced processing. Integration is through `vsp1_pipeline`/`vsp1_entity`/DLM/WPF/RPF helpers; main risks are state/lock ordering around stop/run, the entity-list ordering contract for partitioning, and a visible index-arithmetic hazard in `vsp1_get_format_info_by_index()` if HSIT formats are exposed without the Gen2-only table layout it assumes.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_pipe.h`
Public pipeline header for the VSP1 block: it defines `struct vsp1_format_info`, `enum vsp1_pipeline_state`, `struct vsp1_partition`, and `struct vsp1_pipeline`, plus the exported format/pipeline helpers used by RPF/WPF/video/VSPX code. The important study point is the pipeline object shape: readiness is tracked by a bitmask, entity order is semantically significant for partition propagation, and cached `stream_config` plus `part_table` are the main cross-frame configuration assets.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_regs.h`
Hardware ABI header for Renesas VSP1: it maps register offsets, bitfields, routing node IDs, and hardware format IDs consumed by nearly every VSP1 implementation file. This file is integration-critical because driver logic writes these constants into display lists and MMIO; study suspicious definitions such as `VI6_BRU_INCTRL_DnON` referencing `n` without a parameter and the negative `VI6_LIF_OFFSET`, both of which demand careful call-site usage.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rpf.c`
Implements the Read Pixel Formatter entity: stream config programs strides, input format/CSC/byte swap, Gen4 extended input packing, BRx placement, alpha mode, and per-frame/per-partition source addresses, including interlaced auto-field pre-command support. Dependencies are `vsp1_rwpf`, display lists, `vsp1_pipe`, and V4L2 subdev state; main risks are the complex address math, Gen3+ manual U/V plane swapping for 3-planar formats, and the interlaced pre-command path’s reliance on preallocated extended command layout per RPF index.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rwpf.c`
Shared V4L2 subdev pad/control implementation for RPF/WPF blocks: it enumerates mbus codes, constrains source vs sink formats, propagates colorspace/crop, and installs the common alpha-component control. Integration role is to present RWPF entities as media subdevices sitting between video nodes and the internal pipeline; study the RGB/YUV-only conversion rule, HSV isolation, and YUV crop alignment logic, especially the explicit note that invalid odd-sized sink formats are expected to fail later at link validation rather than here.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rwpf.h`
Shared RWPF data model: `struct vsp1_rwpf` carries entity identity, V4L2 controls, negotiated pixel format, selected `vsp1_format_info`, alpha/flip/output-format state, current DMA addresses, writeback flag, and the WPF display-list manager pointer. This header is the glue between video nodes, pipeline logic, and formatter implementations; study `pipe_index`, `flip.pending/active`, and `mem.addr[3]`, since those fields drive readiness, per-frame rotation/flip, and partitioned DMA programming.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_sru.c`
Implements the Super Resolution Unit: private intensity control, sink/source format negotiation with optional 2x upscale, stream register programming from a six-entry parameter table, and partition metadata updates. It depends on generic entity/subdev helpers and `vsp1_pipe`; the main study point is that scaling policy is heuristic (`output_area > input_area * 9 / 4` triggers 2x) and partition width caps are specialized for overlap support, so SRU behavior is more policy-driven than pure format clamping.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_sru.h`
Minimal SRU interface header defining pad indices, `struct vsp1_sru`, and the create helper. Its main value is showing that SRU state is intentionally tiny in this layer: nearly all behavior comes from generic `vsp1_entity` state plus the single `intensity` knob.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uds.c`
Implements the up/down scaler with local scaling math (`uds_output_size`, limits, passband width, approximate ratio computation), pad negotiation, stream programming, partition clip programming, and alpha-value injection via `vsp1_uds_set_alpha()`. Integration is tight with pipeline alpha propagation and partition slicing; the big visible risk is the `uds_compute_ratio()` “TODO approximation”, which means sizing and filter decisions are knowingly approximate rather than exact hardware-derived math.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uds.h`
Header for the UDS entity, exposing the `scale_alpha` policy bit, pad IDs, creation helper, and the alpha-programming helper used by pipeline code. Study note: the only explicit mutable policy here is whether alpha is scaled, which is decided upstream by pipeline setup based on BRx presence and input format alpha capability.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uif.c`
Implements the User Logic Interface statistics/cropping block: direct CRC register readback, sink-crop selection API, stream-time crop register programming, and an SoC-specific M3-W horizontal-coordinate quirk. Dependencies are V4L2 subdev/media entity helpers and display lists; risk is mostly hardware-specific correctness, especially the halving of horizontal coordinates/width on `r8a7796`.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uif.h`
UIF header defining pad IDs, `struct vsp1_uif`, and the exported create/CRC helpers. It is small but important because it documents the only persistent per-instance quirk bit (`m3w_quirk`) that changes register interpretation.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_video.c`
Primary V4L2 video-node and streaming orchestration layer for VSP1: it owns format try/set for userspace, buffer lifecycle, media-pipeline discovery/building, partition-table setup, cached stream configuration, stream start/stop, suspend/resume, and frame-end buffer completion. Integration spans media graph traversal, V4L2/vb2, DLM, RPF/WPF/subdev state, and `vsp1_pipeline`; study the `pipe_index`/`buffers_ready` convention, the deferred link validation at `streamon`, and the fact that partition chains may degrade to incomplete output if extra display lists cannot be allocated.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_video.h`
Video-node data structures: `vsp1_vb2_buffer` wraps vb2 buffers with queued linkage and resolved DMA addresses, while `vsp1_video` binds a video device to a single RWPF plus queue and IRQ-side buffer list state. This header is the boundary between userspace-facing V4L2 nodes and the internal pipeline; the key study note is that queueing is per-video-node but frame sequencing comes from the shared pipeline object.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_vspx.c`
Gen4 VSPX/ISP-facing path that repurposes VSP1 as a single-shot transport engine: it creates a dedicated pipeline (`RPF0 -> IIF -> WPF0`), exports ISP helper symbols, maps ISP fourccs onto VSP1-compatible stand-ins, prepares/runs display-list jobs, and handles frame-end completion. Main risks are visible and hardware-driven: RAW/config buffers are encoded through surrogate V4L2 formats, ConfigDMA rejects `<= 16` pairs due to a documented HW bug, and the implementation is intentionally hardwired to one pipeline topology.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_vspx.h`
Tiny header exposing VSPX init/cleanup to the rest of the VSP1 driver. It signals that VSPX is internally managed and not a large standalone surface in this subset; the detailed API lives instead in exported symbols from `vsp1_vspx.c`.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_wpf.c`
Implements the Write Pixel Formatter: WPF-specific controls for flip/rotation, stream programming for output format/CSC/interrupts/writeback, per-frame application of pending flips, per-partition destination clip/address programming, and DLM lifecycle ownership. Integration is with video output/capture nodes, display lists, and pipeline partitioning; the main study area is the destination address math under partitioning plus rotate/flip combinations, because it determines where each slice lands in memory and is the most error-prone logic here.

## `sources/bpf-next/drivers/media/platform/rockchip/Kconfig`
Top-level Rockchip media platform menu that simply pulls in `rga`, `rkcif`, `rkisp1`, and `rkvdec`. Integration role is build composition only; study note is that this subset contains both mem2mem graphics (`rga`) and capture (`rkcif`) branches beneath the same platform umbrella.

## `sources/bpf-next/drivers/media/platform/rockchip/Makefile`
Top-level Rockchip media makefile selecting the four child directories unconditionally under `obj-y`. This is pure build wiring; it matters because per-driver `CONFIG_` gating is deferred to each child directory’s own `Makefile`.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/Kconfig`
Kconfig entry for the Rockchip Raster Graphic Accelerator mem2mem driver, with V4L2 mem2mem/video dependencies and `VIDEOBUF2_DMA_SG`/`V4L2_MEM2MEM_DEV` selects. The main configuration study point is that this driver is SG-backed rather than contiguous-DMA-backed, which explains the descriptor/MMU machinery in `rga-buf.c`.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/Makefile`
Build file for the Rockchip RGA driver, linking `rga.o`, `rga-hw.o`, and `rga-buf.o` into `rockchip-rga.o` behind `CONFIG_VIDEO_ROCKCHIP_RGA`. This mirrors the code split cleanly: core V4L2/device logic, hardware command generation, and buffer/MMU preparation.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga-buf.c`
vb2 queue/buffer implementation for RGA: it sizes queues from `rga_frame.pix`, allocates a per-buffer coherent descriptor table, fills MMU descriptors from SG DMA pages, computes planar offsets, and handles runtime-PM stream start/stop. Major visible risks are an off-by-one bound check in `fill_descriptors()` (`>` instead of `>=`), and fallback plane offsets computed from `width * height` rather than stride-aware layout, which is easy to get wrong for padded formats.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga-hw.c`
Programs the RGA command buffer and starts jobs: it computes scaling factors, derives source/destination address offsets for crop/rotation/mirroring, writes MMU base addresses, selects CSC/format/stride/active-size fields, and kicks the engine. Integration is via `rga_ctx` and the command buffer allocated in `rga.c`; key risks are the heavy reliance on bitfield unions for hardware layout, special-case version quirks in scaling setup, and a strong size-unit ambiguity around `RGA_CMDBUF_SIZE` because this file treats it as a count of `u32` registers.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga-hw.h`
RGA hardware ABI header: register addresses, format IDs, mode constants, and union layouts for command-buffer fields. It is essential binary-tooling context for `rga-hw.c`; study `RGA_CMDBUF_SIZE` carefully because it is defined as `0x20` but used like a 32-word register window elsewhere, making unit interpretation a likely bug source.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga.c`
Main Rockchip RGA mem2mem driver: it defines supported formats, per-file context creation, ioctl handlers for format/crop/control, mem2mem scheduling, ISR completion, DT/clock/reset/PM handling, command-buffer allocation, and video-device registration. The most important visible risk is cross-file: `dma_alloc_attrs()` allocates only `RGA_CMDBUF_SIZE` bytes while `rga-hw.c` writes/clears `RGA_CMDBUF_SIZE * 4` bytes and syncs `PAGE_SIZE`, which strongly suggests a command-buffer size mismatch/overflow bug.

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga.h`
Core shared types for RGA: `rga_fmt`, `rga_frame`, per-context control/crop state, device state, per-buffer descriptor state, and MMIO helper inlines. Integration is straightforward across all RGA C files; the best study anchors are `rga_frame`’s cached `stride/size/crop`, `rga_vb_buffer`’s MMU descriptor ownership, and the separation between context controls and device-global execution state (`curr`, `ctrl_lock`, `mutex`).

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/Kconfig`
Kconfig entry for the Rockchip Camera Interface driver, declaring platform/video/PM/clock dependencies and selecting media-controller, contiguous vb2, fwnode, and subdev API support. This shows the CIF branch is capture-oriented and media-graph-based, unlike the mem2mem RGA path.

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/Makefile`
Build file for `rockchip-cif.o`, split into DVP capture, MIPI capture, device, interface, and stream objects. Even without the child sources here, this manifest makes the internal layering visible: transport-specific capture frontends feed shared device/interface/stream code.
