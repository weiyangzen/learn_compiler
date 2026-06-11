## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-queue.c`
- Purpose: videobuf2 queue implementation for IPU6 ISYS capture queues, covering DMA mapping, buffer lifecycle, stream start/stop, firmware submission, and completion back to userspace.
- Key symbols/config: `ipu6_isys_buf_init/cleanup()` map SG tables and cache `dma_addr`; `buffer_list_get()` aggregates one buffer per queue into a firmware frame set; `ipu6_isys_stream_start()` and `buf_queue()` push `IPU6_FW_ISYS_SEND_TYPE_STREAM_CAPTURE` work; `start_streaming()/stop_streaming()` coordinate media-pipeline setup, firmware open/close, queue registration, and watermark updates.
- Dependencies/integration/risks: tightly coupled to `ipu6-isys-video.*`, firmware ABI structs, vb2, V4L2 media routing, and stream state in `struct ipu6_isys_stream`; locking is split across queue spinlocks, `stream->mutex`, and global `stream_mutex`, so ordering is important; recovery paths mark `need_reset` if active buffers remain, indicating FW/HW desynchronization is expected failure handling.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-queue.h`
- Purpose: queue-side data model for ISYS capture buffers and per-video queue state.
- Key symbols/config: `struct ipu6_isys_queue` holds vb2 queue plus `active`/`incoming` lists and `fw_output`; `struct ipu6_isys_video_buffer` extends `vb2_v4l2_buffer` with `ipu6_isys_buffer` and cached `dma_addr`; helper container macros translate between vb2, queue, and driver-private wrappers.
- Dependencies/integration/risks: exported helpers are used by video and firmware-response paths; `str2mmio_flag` is the per-buffer error latch used when firmware reports stream-to-MMIO issues; correctness depends on callers moving list nodes only under the queue spinlock.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.c`
- Purpose: generic V4L2-subdev helpers for IPU6 ISYS bridge-style entities, especially format/routing state and media-bus code utilities.
- Key symbols/config: `ipu6_isys_mbus_code_to_bpp()` and `...to_mipi()` translate media-bus codes into bit-depth / CSI-2 DT values; `ipu6_isys_subdev_set_fmt()` clamps dimensions, validates supported codes, mirrors sink format to the opposite source route, and resets crop; `subdev_set_routing()` installs a default 1:1 route with a canned format.
- Dependencies/integration/risks: depends on V4L2 streams-aware state APIs and route lookup helpers; `ipu6_isys_get_src_stream_by_src_pad()` is used elsewhere to recover stream IDs from routing state; unsupported codes trigger `WARN_ON`, so unknown sensor formats are treated as driver bugs rather than soft negotiation failures.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.h`
- Purpose: declares the reusable ISYS subdevice wrapper and the generic subdev helper APIs.
- Key symbols/config: `struct ipu6_isys_subdev` embeds `v4l2_subdev`, supported code table, pads, optional control initializer, and a `source` field representing the SSI stream source; `to_ipu6_isys_subdev()` is the core cast helper.
- Dependencies/integration/risks: consumed by CSI-2 receiver code and video stream setup; `supported_codes` is caller-owned policy, so wrong tables will propagate into format negotiation and MIPI DT selection; routing and format helpers assume modern streams-capable subdev state.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-video.c`
- Purpose: top-level V4L2 video-node implementation for ISYS capture, spanning format negotiation, media-link validation, firmware stream open/start/stop/close, stream allocation, and runtime watermark calculation.
- Key symbols/config: `ipu6_isys_pfmts[]` is the driver’s visible pixel/meta format table mapping V4L2 formats to media-bus codes and firmware frame formats; `ipu6_isys_try_fmt_cap()` aligns stride to 64 bytes and inflates `sizeimage` for DMA overshoot; `ipu6_isys_video_set_streaming()` is the central bridge between media-subdevice stream enablement and firmware commands.
- Dependencies/integration/risks: depends on queue code, CSI-2 helpers, power-managed firmware transport, and routing state from subdevices; stream ownership is shared across multiple video devices via `ipu6_isys_stream`, so `nr_queues/nr_streaming` bookkeeping is critical; watermark/IWAKE math can disable power optimizations if sensor controls do not expose reliable pixel rate or hblank.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-video.h`
- Purpose: shared types and APIs for ISYS video nodes and multi-queue stream state.
- Key symbols/config: `struct ipu6_isys_stream` models a firmware stream/VC with mutexes, completions, output-pin queue map, SOF sequence cache, and queue list; `struct ipu6_isys_video` is the per-node object with formats, stream pointer, CSI-2 binding, and watermark state; `struct ipu6_isys_pixelformat` defines the format conversion contract used throughout.
- Dependencies/integration/risks: included by queue and isys core headers, so it is the central type hub; `IPU6_ISYS_OUTPUT_PINS` and `IPU6_ISYS_MAX_PARALLEL_SOF` are firmware-facing sizing limits; stream sequencing logic assumes only two parallel SOF timestamps are needed.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys.c`
- Purpose: auxiliary-driver implementation for the ISYS block: device registration, async sensor binding, IRQ dispatch, runtime PM, firmware response handling, and IWAKE/LTR/DID policy.
- Key symbols/config: `isys_stream_init()` prepares the fixed stream pool; `isys_register_devices()` wires media device, video nodes, CSI-2 subdevices, and notifier; `isys_isr()` multiplexes CSI IRQs and firmware SW IRQs; `update_watermark_setting()` computes GDA/IWAKE thresholds and fabric LTR/DID programming from active stream data rates.
- Dependencies/integration/risks: integrates with PCI-level bus device glue, MMU, buttress/TSC, firmware ABI, V4L2 async sensor discovery, and CSI-2 receiver code; `isys_iwake_watermark_cleanup()` calls `list_del()` on the list head itself, which is notable and worth checking against intended list lifetime; firmware-message buffer pools are manually managed and reused between free/in-flight lists, so ownership bugs would directly affect capture command flow.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys.h`
- Purpose: public internal header for ISYS core state, limits, queue sizes, watermark structs, and firmware-message pool types.
- Key symbols/config: defines stream/queue sizing (`IPU6_ISYS_MAX_STREAMS`, send/recv queue sizes, image bounds), SRAM granularity variants, `struct isys_iwake_watermark`, and the master `struct ipu6_isys`; `struct isys_fw_msgs` is the DMA-backed union used for both frame and stream config firmware commands.
- Dependencies/integration/risks: ties together bus-device, media-device, MMU, CSI-2, video, and firmware layers; `need_reset` is a cross-cutting fault flag checked on open and on PM close; this header encodes several ABI-relevant limits that must remain aligned with firmware/platform data.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-mmu.c`
- Purpose: software page-table manager and hardware init path for IPU6 MMUs, including TLB invalidation, dummy/trash mappings, IOVA allocation, and map/unmap helpers.
- Key symbols/config: two-level 4K page-table layout is defined by `ISP_L1PT_*`/`ISP_L2PT_*`; `tlb_invalidate()` contains a hardware workaround hook via `insert_read_before_invalidate`; `allocate_trash_buffer()` reserves an 8 MB IOVA range all pointing to one page for MMU-v2 cache/TLB eviction behavior.
- Dependencies/integration/risks: depends on Linux DMA/IOMMU IOVA helpers and platform MMU descriptors from `ipu6.h`; mapping paths flush cachelines for page-table coherence and hold `mmu_info->lock` while editing; cleanup order is subtle because some L2 pages are DMA-mapped lazily and `ipu6_mmu_destroy()` must unwind both IOVA state and child DMA mappings correctly.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-mmu.h`
- Purpose: declarations for MMU objects and exported MMU operations.
- Key symbols/config: `struct ipu6_mmu_info` owns the software page tables and aperture metadata; `struct ipu6_mmu` owns hardware blocks, trash-buffer state, readiness flag, and `tlb_invalidate` callback.
- Dependencies/integration/risks: shared between PCI core and subsystem devices (`isys`/`psys`); `ready` is separately locked from page-table edits, so callers must not assume map/unmap implies active hardware; exported map/unmap APIs operate on raw aligned addresses and sizes.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-buttress-regs.h`
- Purpose: register and bitfield definitions for the buttress/power-management/security block shared by IPU6 subsystems.
- Key symbols/config: frequency-control registers, power-state FSM masks, IPC doorbell/status registers, ISR bits, TSC control registers, and security/authentication flags are defined here.
- Dependencies/integration/risks: used by PCI core and buttress logic to authenticate firmware, manage power, and synchronize timestamps; many values are hardware-ABI constants, so mistakes here are systemic; the file mixes generic and platform-specific aliases, so consumers need to pick the right family-specific constant.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-isys-csi2-reg.h`
- Purpose: hardware register map and bit definitions for ISYS CSI-2 ports, hub, PPI2CSI, FE, and top-level IRQ routing.
- Key symbols/config: `CSI_REG_PORT_BASE(id)`, per-port IRQ base offsets, FE/PPI configuration enums, and top IRQ register offsets for both older IPU6 and MTL `V6` layouts; `IPU6_ISYS_UNISPART_IRQ_CSI2(port)` encodes how a port contributes four IRQ lines into the top-level interrupt word.
- Dependencies/integration/risks: consumed by ISYS probe/IRQ setup and CSI-2 driver code; register offsets are ABI-critical and platform-dependent; comments are useful for reconstructing signal routing, especially FE/CSI sync/stream-to-memory IRQ assignments.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-regs.h`
- Purpose: common IPU6 subsystem register offsets and assorted hardware constants spanning ISYS, PSYS, MMU, SPC, DMA AB, and remapping flags.
- Key symbols/config: subsystem offsets, MMU stream-ID register offsets, top-level ISYS/PSYS IRQ registers, SPC status bits, no-remapping constants for S2M/CSI BE, and DMA AB group register locations.
- Dependencies/integration/risks: shared broadly across PCI core, MMU, and ISYS logic; incorrect constants would break register programming across multiple blocks; some definitions overlap conceptually with buttress/CSI headers, so study consumers to see which namespace is authoritative for a given block.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6.c`
- Purpose: top-level PCI driver that identifies IPU6 variants, loads firmware, initializes buttress/MMUs, creates ISYS and PSYS auxiliary devices, and handles PCI/system PM and reset.
- Key symbols/config: `isys_ipdata` and `psys_ipdata` are the built-in platform-data templates, including MMU stream-block layouts; `ipu6_internal_pdata_init()` patches those templates per hardware generation; `ipu6_pci_probe()` sequences BAR mapping, DMA mask setup, MSI policy, buttress init, firmware validation, aux-device creation, PSYS MMU bring-up, firmware authentication, and runtime PM handoff.
- Dependencies/integration/risks: anchors the entire driver stack and passes ABI-critical hardware topology to child drivers; global static platform-data structs are mutated at probe time, so assumptions about immutability or multi-device concurrency would need scrutiny; cleanup paths are layered and easy to get wrong because resources are split across devm, manual MMU teardown, aux-bus devices, firmware mappings, and PM state.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6.h`
- Purpose: central IPU6 shared header for device identity, firmware names, hardware-version helpers, MMU hardware descriptors, and ISYS/PSYS platform-data structs.
- Key symbols/config: `enum ipu6_version` plus `is_ipu6*()` helpers gate many generation-specific branches; `struct ipu6_mmu_hw` describes hardware stream cache partitioning and ZLW settings; `struct ipu6_isys_internal_pdata` carries per-platform limits such as stream counts, SRAM geometry, IRQ registers, and enhanced-IWAKE flags.
- Dependencies/integration/risks: this is the schema connecting PCI probe-time detection to child-driver behavior; comments around MMU trash/ZLW behavior explain important hardware assumptions not obvious from code alone; header-level limits and block sizes must stay synchronized with firmware expectations.

## `sources/bpf-next/drivers/media/pci/intel/ivsc/Kconfig`
- Purpose: build-time configuration entry for Intel Visual Sensing Controller support.
- Key symbols/config: `CONFIG_INTEL_VSC` depends on `INTEL_MEI`, `ACPI`, and `VIDEO_DEV`, selects media-controller and fwnode/subdev APIs, and documents the split into ACE and CSI MEI-driven modules.
- Dependencies/integration/risks: build enablement is all-or-nothing for both `ivsc-ace` and `ivsc-csi`; `depends on IPU_BRIDGE || !IPU_BRIDGE` effectively tolerates builds with or without the bridge enabled, which matters because the runtime code still calls `ipu_bridge_init()`.

## `sources/bpf-next/drivers/media/pci/intel/ivsc/Makefile`
- Purpose: ties `CONFIG_INTEL_VSC` to two loadable modules.
- Key symbols/config: `ivsc-csi.o` is built from `mei_csi.o`; `ivsc-ace.o` is built from `mei_ace.o`.
- Dependencies/integration/risks: module split matches the Kconfig help text and the runtime ownership/routing split in code; no extra objects are linked, so all behavior lives in the two MEI client sources.

## `sources/bpf-next/drivers/media/pci/intel/ivsc/mei_ace.c`
- Purpose: MEI client for the IVSC Algorithm Context Engine, responsible for switching camera sensor ownership between IVSC firmware and host.
- Key symbols/config: command/notification wire formats are packed bitfields (`ace_cmd_hdr`, `ace_notif_hdr`); `mei_ace_send()` enforces one in-flight command using `completion` plus `mutex`; probe fetches firmware ID, sets up a runtime-PM device link to the CSI client, and schedules work to switch ownership to host and clear ACPI dependencies.
- Dependencies/integration/risks: depends on MEI CL bus, ACPI, runtime PM, and sibling CSI device discovery via UUID-derived child name; the device-link code stores `csi_dev` after `put_device(csi_dev)`, so lifetime assumptions deserve review; ownership changes are used during runtime suspend/resume, so failed MEI transactions directly affect sensor availability.

## `sources/bpf-next/drivers/media/pci/intel/ivsc/mei_csi.c`
- Purpose: MEI client plus V4L2 subdevice bridge for IVSC-controlled CSI-2 routing and link configuration.
- Key symbols/config: firmware commands are minimal (`CSI_SET_OWNER`, `CSI_SET_CONF`), with link frequency quantized by `CSI_LINK_FREQ(x)` into 100 kHz units; the driver exposes a 2-pad subdevice, async-binds the upstream remote sensor, proxies `s_stream`, and publishes a read-only privacy control updated from firmware notifications.
- Dependencies/integration/risks: depends on MEI, V4L2 async graph discovery, `ipu_bridge_init()`, and a visible IPU6 PCI device; `mei_csi_set_stream()` switches CSI ownership to host, programs link parameters from upstream `link_freq`, then starts the remote sensor stream, reverting ownership on failure; streaming state is tracked locally with no refcounting, so concurrent users would rely on higher-level media graph serialization.

## `sources/bpf-next/drivers/media/pci/ivtv/Kconfig`
- Purpose: configuration menu for the legacy Conexant `ivtv` PCI capture stack, its ALSA sidecar, and framebuffer support.
- Key symbols/config: `VIDEO_IVTV` selects a large set of helper codecs/subdevices; `VIDEO_IVTV_ALSA` depends on `SND`; `VIDEO_FB_IVTV_FORCE_PAT` documents a PAT-related fallback where framebuffer memory becomes uncached.
- Dependencies/integration/risks: configuration makes the ivtv stack heavily dependent on ancillary media drivers; the help text is useful context for why `ivtv-alsa` exists separately from the main V4L2 PCM path.

## `sources/bpf-next/drivers/media/pci/ivtv/Makefile`
- Purpose: object list for the ivtv core module, ALSA extension, and framebuffer module.
- Key symbols/config: `ivtv-objs` enumerates the main driver compilation units; `ivtv-alsa-objs` contains `ivtv-alsa-main.o` and `ivtv-alsa-pcm.o`; extra include paths pull tuner and DVB frontend headers.
- Dependencies/integration/risks: indicates `ivtv-alsa` is intentionally thin and layered on top of core ivtv objects rather than standalone hardware access.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-alsa-main.c`
- Purpose: ALSA card registration layer that attaches an ALSA capture interface to an existing ivtv V4L2 device.
- Key symbols/config: module params are `debug` and `index[]`; `snd_ivtv_init()` allocates the ALSA card, wraps it in `struct snd_ivtv_card`, creates the PCM device, and registers it; module init sets global hook `ivtv_ext_init = &ivtv_alsa_load`, so ivtv core can invoke this extension when devices appear.
- Dependencies/integration/risks: depends on ivtv core exposing `ivtv_ext_init`, stream arrays, and V4L2 device lifetime; load/unload walks PCI driver devices and frees attached ALSA cards indirectly; error paths mix `snd_card_free(sc)` with explicit `kfree(itvsc)`, so ownership of `sc->private_data` is worth following carefully when studying double-free resilience.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-alsa-pcm.c`
- Purpose: ALSA PCM capture implementation that consumes ivtv’s PCM encoder stream and feeds ALSA ring buffers.
- Key symbols/config: `snd_ivtv_hw_capture` fixes format/rate/channels to 48 kHz stereo S16_LE; `ivtv_alsa_announce_pcm_data()` copies ivtv PCM payloads into `runtime->dma_area`, updates `hwptr_done_capture`, and signals period elapsed; `snd_ivtv_pcm_capture_open()/close()` claim/release the ivtv PCM stream and hook/unhook `itv->pcm_announce_callback`.
- Dependencies/integration/risks: bridges ALSA callbacks to ivtv stream control and uses ivtv serialization lock via helpers in `ivtv-alsa.h`; buffer management is software-only via vmalloc-backed ALSA buffers; pointer accounting uses both ALSA stream lock and a separate spinlock in different paths, so study wraparound and synchronization if debugging underrun/overrun behavior.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-alsa-pcm.h`
- Purpose: tiny declaration header for ALSA PCM creation.
- Key symbols/config: exports `snd_ivtv_pcm_create(struct snd_ivtv_card *itvsc)`.
- Dependencies/integration/risks: intentionally minimal; all real state lives in `ivtv-alsa.h` and ivtv core headers.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-alsa.h`
- Purpose: shared ALSA-side ivtv wrapper definitions, locking helpers, and debug macros.
- Key symbols/config: `struct snd_ivtv_card` stores the linked `v4l2_device`, ALSA card, substream pointer, and capture pointer counters; `snd_ivtv_lock()/unlock()` reuse ivtv’s `serialize_lock`; debug macros emit messages keyed by `ivtv_alsa_debug`.
- Dependencies/integration/risks: header assumes access to ivtv core types/macros such as `to_ivtv()` and `struct ivtv`; since locking is borrowed from ivtv V4L2 paths, ALSA and V4L2 users are serialized together by design.
