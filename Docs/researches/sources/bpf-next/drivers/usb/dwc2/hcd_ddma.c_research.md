# Research: sources/bpf-next/drivers/usb/dwc2/hcd_ddma.c

Source group: `group-003408-7dc21814afa3`
Grouped report: `Docs/researches/groups/group-003408-7dc21814afa3_research.md`

## `sources/bpf-next/drivers/usb/dwc2/hcd_ddma.c`

Purpose: descriptor-DMA-specific host implementation. It allocates/programs DMA descriptor rings and frame lists, starts DDMA transfers, and completes them by walking descriptor status instead of FIFO/request-queue logic.

Important symbols/configuration:
- Descriptor/frame-list utilities: `dwc2_frame_list_idx()`, `dwc2_desclist_idx_inc/dec()`, `dwc2_max_desc_num()`, `dwc2_frame_incr_val()`.
- Memory management: `dwc2_desc_list_alloc/free()`, `dwc2_frame_list_alloc/free()`, `dwc2_hcd_qh_init_ddma()`, `dwc2_hcd_qh_free_ddma()`.
- Periodic scheduling hardware enablement: `dwc2_per_sched_enable()`, `dwc2_per_sched_disable()`, `dwc2_update_frame_list()`.
- Transfer startup: `dwc2_init_non_isoc_dma_desc()`, `dwc2_init_isoc_dma_desc()`, `dwc2_hcd_start_xfer_ddma()`.
- Completion: `dwc2_complete_non_isoc_xfer_ddma()`, `dwc2_complete_isoc_xfer_ddma()`, `dwc2_hcd_complete_xfer_ddma()`.
- Descriptor programming details:
  - Non-isochronous descriptors use `HOST_DMA_NBYTES_*`, `HOST_DMA_SUP`, `HOST_DMA_IOC`, `HOST_DMA_EOL`, `HOST_DMA_A`.
  - Isochronous descriptors use frame-based indexing, `HOST_DMA_ISOC_NBYTES_*`, and special IOC placement logic.
- Constants shaping behavior: `MAX_DMA_DESC_NUM_GENERIC`, `MAX_DMA_DESC_NUM_HS_ISOC`, `MAX_ISOC_XFER_SIZE_FS`, `MAX_ISOC_XFER_SIZE_HS`, `DESCNUM_THRESHOLD`.

Dependencies:
- Uses `struct dwc2_qh`, `dwc2_host_chan`, `dwc2_qtd`, and DDMA hooks declared in `hcd.h`.
- Depends on DWC2 register access and host-channel start/halt helpers from `hcd.c`/`core.h`.
- Uses Linux DMA APIs for mapping/syncing descriptor memory and frame lists.

Integration role:
- Activated when `hsotg->params.dma_desc_enable` is true.
- Replaces the slave/buffer-DMA packet queueing path with descriptor-ring programming, especially for high-throughput and periodic endpoints.
- Maintains `HFLBADDR` frame-list state for periodic DDMA scheduling and cooperates with the generic scheduler by releasing/reassigning channels and re-adding QHs.

Risks:
- Explicitly rejects split transfers in DDMA mode (`dwc2_hcd_qh_init_ddma()` returns `-EINVAL`), so scheduling logic must keep split-capable endpoints out of this mode.
- DMA sync directions look asymmetric in a few alloc/free paths (`DMA_TO_DEVICE` mapping paired with `DMA_FROM_DEVICE` unmap), which is worth extra scrutiny when auditing correctness.
- Isochronous logic is frame-rollover sensitive and uses nontrivial “skip frame” heuristics to avoid racing hardware fetch of the wrong descriptor.
- `dwc2_release_channel_ddma()` includes defensive logic for double cleanup, implying known disconnect/endpoint-disable edge cases.
- Completion semantics differ by transfer type; isochronous completion largely relies on per-packet status, while non-isoc completion updates wrapped URB state incrementally.

Study notes:
- Read this after `dwc2_assign_and_init_hc()` / `dwc2_hc_start_transfer_ddma()` in `hcd.c`; that gives the generic-to-DDMA handoff.
- The two mental models are:
  - Non-isoc DDMA: linear descriptor list over one or more QTDs.
  - Isoc DDMA: circular frame-indexed descriptor schedule tied to `FrameList`.
- IOC placement policy is central to how often software re-enters completion scanning, especially for isochronous streams.
