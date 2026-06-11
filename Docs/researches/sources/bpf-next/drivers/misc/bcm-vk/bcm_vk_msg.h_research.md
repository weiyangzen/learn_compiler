# Research: sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_msg.h

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_msg.h`
- Purpose: local ABI for bcm-vk messaging, queue metadata, per-open context state, pending work entries, and DMA-related message layout.
- Key symbols: `struct bcm_vk_msgq` mirrors device queue control in shared memory; `struct vk_msg_blk` is the fixed 16-byte transport unit; `struct bcm_vk_ctx` tracks per-file session/pid/waitqueue; `struct bcm_vk_wkent` holds original request, response, and SG DMA state.
- Dependencies/integration: includes UAPI `linux/misc/bcm_vk.h` plus local `bcm_vk_sg.h`; constants like `VK_MSGQ_MAX_NR`, `VK_MSGQ_PER_CHAN_MAX`, `VK_SIMPLEX_MSG_ID`, `VK_FID_*`, `VK_CMD_*` shape both transport and userspace-visible semantics.
- Risks: `to_v_msg[] __counted_by(to_v_blks)` relies on callers sizing allocations correctly; queue-size comments imply power-of-two ring logic via `q_mask`, so bad firmware-advertised sizes would break indexing.
- Study notes: this header is the best map for the driver’s internal protocol: queue count limits, message fields, and shutdown/init/transfer function IDs all live here.
