## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2-regs.h`
- Purpose: hardware register map and bitmask catalog for IPU7 ISYS CSI-2, covering main interrupt blocks, PHY/CDPHY/DPHY register windows, CSI2 host/adaptation/legacy IRQ blocks, generator/MGC blocks, and common GP registers.
- Important symbols: `IS_MAIN_*` and `IS_IO_*` define MMIO regions; `IS_IO_CDPHY_BASE(i)`, `IS_IO_CSI2_HOST_BASE(i)`, `IS_IO_CSI2_ADPL_PORT_BASE(i)`, `IS_IO_CSI2_ERR_LEGACY_IRQ_CTL_BASE(i)`/`SYNC_...` are the main per-port address constructors.
- Configuration/ABI relevance: enums such as `CSI_FE_MODE_TYPE`, `CSI_FE_INPUT_MODE`, `MGC_CSI_ADPL_TYPE`, and `CSI2HOST_SELECTION` encode hardware programming values used by the driver/firmware boundary.
- Integration role: consumed directly by CSI-2 stream bring-up, IRQ enable/disable, IRQ decoding, PHY configuration, MIPI generator setup, and top-level ISYS IRQ wiring.
- Risks: duplicate macro names exist (`SCRAMBLING`, `SPARE_RW`, `SPARE_RO` redefined in different register groups), so inclusion order and human reading can be error-prone; most register definitions are raw offsets with no typed grouping, making wrong-block accesses easy.
- Study notes: the file separates legacy CSI IRQ flow from newer adapter/host blocks; the `IPU7_*_IRQ_MASK` constants and `IPU7_CSI_RX_SYNC_FS_VC`/`FE_VC` patterns are the key pieces later used in ISR logic.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2.c`
- Purpose: V4L2 subdev implementation for one CSI-2 receiver port, including format/crop behavior, per-port stream enable/disable, PHY power sequencing, event subscription, and remote CSI-2 frame descriptor lookup.
- Important symbols: `csi2_supported_codes[]` is the local mbus whitelist; `ipu7_isys_csi2_enable_stream()`/`disable_stream()` perform hardware sequencing; `ipu7_isys_csi2_enable_streams()`/`disable_streams()` bridge V4L2 stream operations to the remote sensor subdev.
- Dependencies: media graph helpers, V4L2 subdev routing/state APIs, `ipu7_isys_subdev_*` helpers, PHY helpers from `ipu7-isys-csi-phy.h`, and register macros from `ipu7-isys-csi2-regs.h`.
- Integration role: this is the media-graph bridge between external sensors and internal video nodes; it programs legacy IRQs, configures adapter input mode, and exposes SOF events via `V4L2_EVENT_FRAME_SYNC`.
- Risks: stream-mask handling only finds the first set bit, so multi-bit `streams_mask` is effectively treated as one stream; `stream_count` is reference-like but not explicitly locked here; IRQ sync masks are currently zero in the register header, so legacy sync IRQ enable paths may be placeholders depending on platform.
- Study notes: Bayer cropping is vertical-only and updates output Bayer order via `ipu7_isys_convert_bayer_order()`; `ipu7_isys_csi2_get_remote_desc()` is the key place where sensor-provided VC/DT metadata is translated into local stream queue fanout.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2.h`
- Purpose: public type/prototype header for CSI-2 receiver objects inside ISYS.
- Important symbols: `struct ipu7_isys_csi2` embeds `struct ipu7_isys_subdev`, holds `av[]` capture outputs, MMIO base, lane/port/PHY mode, IRQ mask, and runtime `stream_count`.
- Configuration: `IPU7_NR_OF_CSI2_VC` is 16, with 1 sink pad and 8 source pads per CSI-2 block.
- Dependencies: ties together `ipu7-isys-subdev.h` and `ipu7-isys-video.h`; forward-declares stream/isys types to avoid cycles.
- Integration role: defines the object passed across ISR, video-setup, and subdev-registration paths.
- Study notes: `legacy_irq_mask` is per-port top-level IRQ selection, distinct from per-port error/sync mask registers.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-queue.c`
- Purpose: videobuf2 queue implementation and firmware buffer submission logic for capture queues.
- Important symbols: `ipu7_isys_buf_init/cleanup()` map and unmap SG tables for DMA; `buffer_list_get()` aggregates one buffer from each queue in a shared stream; `ipu7_isys_buffer_to_fw_frame_buff()` fills the firmware `ipu7_insys_buffset`; `ipu7_isys_queue_buf_ready()` matches firmware completion back to active buffers by DMA address.
- Dependencies: vb2/vb2-dma-sg, ISYS firmware ABI headers, DMA helpers, stream/video types, and timestamp/sequence tracking from `ipu7_isys_stream`.
- Integration role: this file is the queue-to-firmware bridge. It turns user buffers into firmware capture requests, handles stream start sequencing, and returns buffers with `DONE` or `ERROR`.
- Risks: buffer matching is address-based, so duplicate/reused DMA addresses would be problematic; active/incoming list manipulation spans spinlocks and mutexes and depends on strict ordering; `start_streaming()` warns if no initial buffer list exists, implying queue coordination is fragile.
- Study notes: firmware stream start is lazy. First fully-populated queue set triggers `ipu7_isys_stream_start()`, later buffers use plain capture commands; timestamps are reconstructed from SOF TSC data rather than completion arrival time.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-queue.h`
- Purpose: queue-side data structures and helper macros for buffer ownership tracking.
- Important symbols: `struct ipu7_isys_queue` holds vb2 queue plus `active`/`incoming` lists and firmware output-pin index; `struct ipu7_isys_video_buffer` extends `vb2_v4l2_buffer` with internal buffer node and DMA address.
- Configuration: buffer-list flags `IPU_ISYS_BUFFER_LIST_FL_*` encode whether drained lists should go back to active/incoming and whether vb2 completion should be signaled.
- Integration role: shared contract between queue code, video streaming code, and ISR completion path.
- Risks: only one DMA address is stored per video buffer, so the implementation is effectively single-plane despite vb2 abstractions.
- Study notes: the helper macros show the layering: vb2 buffer -> video buffer -> internal `ipu7_isys_buffer`.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-subdev.c`
- Purpose: generic ISYS subdevice utilities: mbus/MIPI conversion, Bayer-pattern adjustment, format propagation, routing validation, and subdev initialization.
- Important symbols: `ipu7_isys_mbus_code_to_mipi()`, `ipu7_isys_is_bayer_format()`, `ipu7_isys_convert_bayer_order()`, `ipu7_isys_subdev_set_fmt()`, and `subdev_set_routing()`.
- Dependencies: V4L2 subdev state/routing APIs, media bus format constants, MIPI CSI-2 data type constants, and `ipu7_isys_subdev` metadata.
- Integration role: reused by CSI-2 and likely other ISYS subdev-like blocks to standardize format handling and default routing.
- Risks: unsupported mbus code hits `WARN_ON(1)` and returns sentinel `0xff`; routing policy forcibly rewrites all `source_stream` values to `0`, so the driver intentionally collapses source-side stream multiplexing.
- Study notes: the default route is fixed to sink pad 0/stream 0 -> source pad 1/stream 0 with a default 4096x3072 `SGRBG10`; crop reset on format changes is important for downstream assumptions.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-subdev.h`
- Purpose: declaration header for the generic ISYS subdev wrapper and helper APIs.
- Important symbols: `struct ipu7_isys_subdev` stores `v4l2_subdev`, `supported_codes`, media pads, optional control handler/init hook, and a `source` identifier used later as firmware stream source.
- Dependencies: media entity and V4L2 subdev/control headers.
- Integration role: common embedded base class for CSI-2 receiver instances.
- Study notes: `source` is semantically important beyond media topology; later code uses it as the firmware stream-source/port identifier.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-video.c`
- Purpose: V4L2 video-node implementation for ISYS capture outputs, including pixelformat table, ioctl handlers, stream setup/teardown with firmware, and stream-object lifetime management.
- Important symbols: `ipu7_isys_pfmts[]` maps V4L2 pixel formats to mbus codes and firmware frame formats; `ipu7_isys_setup_video()` resolves media topology and remote frame descriptors; `start_stream_firmware()`/`stop_streaming_firmware()`/`close_streaming_firmware()` manage firmware commands and completions.
- Dependencies: V4L2/video/vb2/media-controller stack, ISYS firmware ABI, CSI-2 helpers, queue helpers, power/runtime hooks, and media pipeline helpers.
- Integration role: exposes `/dev/video*` capture nodes and converts a graph-connected CSI2+sensor stream into firmware pin/input-pin configuration.
- Risks: defaulting to `stream 0` is pervasive in several paths; error handling during stream enable after firmware start only stops streaming firmware, not obviously closing it in all cases; format negotiation assumes exact width/height/code match with upstream subdev.
- Study notes: `sizeimage` intentionally includes DMA overshoot padding; `ipu7_isys_fw_pin_cfg()` is the key ABI encoder for `ipu7_insys_stream_cfg`, especially `dt`, unpacking behavior, output pin linkage, and stride.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-video.h`
- Purpose: video-node and stream object declarations for the ISYS capture side.
- Important symbols: `struct ipu7_isys_stream` is the central shared stream state, with mutex, completions, output-pin callbacks, queue list, VC, source entity, and sequence/TSC tracking; `struct ipu7_isys_video` is one capture node bound to a queue and optional CSI-2 receiver.
- Configuration: `IPU_INSYS_OUTPUT_PINS` is 11; `IPU_ISYS_MAX_PARALLEL_SOF` is 2, limiting the depth of SOF timestamp history used for sequence reconstruction.
- Integration role: shared state across video ioctl paths, queue submission, firmware responses, and CSI2 ISR-generated SOF/EOF events.
- Risks: only two SOF timestamps are retained, so high-latency completion matching may fall back to approximate sequence assignment.
- Study notes: one firmware stream corresponds to one CSI VC and may fan out to multiple video queues.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys.c`
- Purpose: top-level ISYS auxiliary driver: probe/remove, media-device registration, async sensor binding, power management, firmware message pool management, and ISR handling.
- Important symbols: `isys_register_devices()` wires media device, video devices, CSI-2 subdevs, media links, and async notifier; `ipu7_get_fw_msg_buf()`/`ipu7_put_fw_msg_buf()` manage DMA-backed firmware message buffers; `isys_isr()` and `isys_isr_one()` process both CSI legacy IRQs and firmware-to-software response IRQs.
- Dependencies: auxiliary bus, V4L2 async/media frameworks, ipu-bridge sensor discovery, MMU/FW/DMA subsystems, CSI-2/video modules, and platform register maps.
- Integration role: this is the subsystem orchestrator. It owns stream tables, powers hardware, registers nodes/subdevs, and routes IRQs into either CSI error/SOF/EOF handling or firmware response completion.
- Risks: `isys_notifier_bound()` ignores the return value of `isys_complete_ext_device_registration()` and still registers subdev nodes; ISR loops depend on `isys_isr_one()` returning `0`/`1` in a non-obvious inverted convention; firmware message buffer recycling uses pointer arithmetic via `container_of` on union members and must stay ABI-stable.
- Study notes: two SOF/EOF paths coexist. Firmware emits `FRAME_SOF/EOF`, but legacy CSI sync IRQs can also trigger stream events; `legacy_irq_mask` differs for IPU7 vs non-IPU7 hardware generations.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys.h`
- Purpose: subsystem-level declarations for ISYS core state and firmware message buffers.
- Important symbols: `struct ipu7_isys` owns media/v4l2 devices, bus device, stream table/refcounts, PM/QoS state, message-buffer pools, async notifier, and CSI-2 array; `struct isys_fw_msgs` wraps either a frame buffset or stream config plus DMA/list metadata.
- Configuration: `IPU_ISYS_MAX_STREAMS` is 16; queue-size constants define FW syscom sizing assumptions; image bounds are `2..8160` x `2..8190`.
- Integration role: shared anchor for nearly every other ISYS source file.
- Risks: the comments mention fields like `syscom` and `isr_bits` that are not present here, suggesting comment drift; `streams_ref_count[]` correctness is critical because stream lookup returns borrowed references.
- Study notes: `ipu7_isys_csi2_config` and `sensor_async_sd` are the glue between fwnode-discovered sensors and CSI-2 ports.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-mmu.c`
- Purpose: software-managed two-level IPU MMU implementation, including page-table allocation, map/unmap, TLB invalidation, hardware programming, and trash-buffer setup.
- Important symbols: `ipu7_mmu_hw_init()` programs MMU/ZLX hardware and allocates a trash page/range; `ipu7_mmu_map()`/`unmap()` enforce alignment and fill L1/L2 tables; `tlb_invalidate()` writes invalidate registers and polls completion.
- Dependencies: Linux DMA API, IOVA allocator, cache flush helpers, IPU DMA wrapper, hardware variant descriptors, and register macros from `ipu7-mmu.h`.
- Integration role: provides IOVA translation services for child IPU blocks; runtime PM resume paths call `ipu7_mmu_hw_init()` before ISYS starts using DMA.
- Risks: page tables are allocated with raw pages and manually DMA-mapped/unmapped, so lifetime bugs are costly; `l2_unmap()` logs “unmap not mapped” but keeps iterating; cleanup mixes page-table ownership and dummy-page ownership in a way that must exactly mirror allocation order.
- Study notes: the design uses a dummy page and dummy L2 PT so unmapped IOVAs resolve safely; `ready` under `ready_lock` gates invalidation/hardware access during suspend/resume.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-mmu.h`
- Purpose: MMU register/offset catalog and public API/types for IPU7/IPU7P5/IPU8 MMU instances.
- Important symbols: large families of `IPU7_*`, `IPU7P5_*`, `IPU8_*` offsets and stream counts describe MMU/UAO/ZLX hardware layouts per generation; `struct ipu7_mmu_info` holds software page-table state; `struct ipu7_mmu` holds hardware instances and ready/trash-buffer state.
- Configuration/ABI relevance: `ISYS_MMID` and `PSYS_MMID` distinguish subsystem MMU domains; register offsets like `MMU_REG_PAGE_TABLE_BASE_ADDR`, `MMU_REG_INVALIDATE_*`, and `ZLX_REG_*` are the programming ABI for `ipu7_mmu_hw_init()`.
- Integration role: consumed by MMU core plus variant setup code elsewhere.
- Risks: this header is highly table-driven and easy to mismatch with silicon generation; incorrect stream counts or offsets would silently misprogram TLB/ZLX blocks.
- Study notes: the per-generation differences suggest the same MMU core code is parameterized entirely by `ipu7_hw_variants`.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-platform-regs.h`
- Purpose: common platform-level UC/IRQ/printf register definitions for ISYS and PSYS.
- Important symbols: `IS_BASE`, `IS_UC_CTRL_BASE`, `PS_BASE`, `TO_SW_IRQ_CNTL_*`, `PRINTF_*`, `IS_UC_TO_SW_IRQ_MASK`, and PSYS-specific IRQ/power-domain constants.
- Integration role: used by ISYS core to enable firmware-to-software IRQs, configure firmware printf behavior, and identify UC-local memory offsets.
- Risks: the header mixes ISYS and PSYS definitions in one namespace; callers must choose the correct base domain manually.
- Study notes: `TO_SW_IRQ_MASK` and `TO_SW_IRQ_FW` are central to the ISR loop in `ipu7-isys.c`.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-syscom.c`
- Purpose: minimal queue-index manipulation helpers for the firmware syscom transport.
- Important symbols: `ipu7_syscom_get_token()` returns the next readable output token or writable input token based on queue indices; `ipu7_syscom_put_token()` advances the matching read/write index; `ipu7_syscom_get_queue_config()` returns the queue-config array located after `syscom_config_s`.
- Dependencies: MMIO `readl/writel`, queue ABI structs from `ipu7_fw_syscom_abi.h`, and the local `ipu7_syscom_context`.
- Integration role: low-level producer/consumer primitive for firmware message passing; higher ISYS FW code likely builds on these helpers.
- Risks: no locking here, so synchronization is expected from the caller/context; queue-full and queue-empty detection depends on one-slot-open ring semantics.
- Study notes: output queues are FW->host readable, input queues are host->FW writable; index MMIO layout is treated as packed ABI via `offsetof`.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-syscom.h`
- Purpose: public declarations for the syscom ring-buffer context and helper APIs.
- Important symbols: `struct syscom_queue_config` stores token array pointer, queue size, token size, and capacity; `struct ipu7_syscom_context` stores queue counts, config array, MMIO index base, and backing DMA memory.
- Integration role: shared transport descriptor between syscom users and `ipu7-syscom.c`.
- Study notes: `queue_mem_dma_addr` plus `queue_mem`/`queue_mem_size` show that queue descriptors and token storage are DMA-visible shared memory, while `queue_indices` is an MMIO doorbell/index area.
