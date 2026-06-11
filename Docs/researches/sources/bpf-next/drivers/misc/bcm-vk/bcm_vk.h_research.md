# Research: sources/bpf-next/drivers/misc/bcm-vk/bcm_vk.h

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk.h`
Purpose: central private header defining VK BAR layout, alert bits, card metadata structures, tty state, driver-wide device state, and cross-file APIs.
Important symbols: BAR register offsets for boot/image loading, firmware status, card telemetry, message queues, and scratch buffers; `struct bcm_vk` is the main device object containing BAR mappings, IRQs, miscdevice, message state, workqueues, tty state, DMA scratch, heartbeat, and alerts.
Dependencies: PCI, miscdevice, firmware, tty, uapi `misc/bcm_vk.h`, and the internal message header.
Integration role: shared ABI for all Broadcom VK source files; it documents the host/card memory-mapped contract extensively.
Risks: many protocol constants are hardcoded against firmware interface semantics; incorrect BAR offsets or semantic-version mismatches will break boot or messaging.
Study notes: `bcm_vk_msgq_marker_valid()` gates readiness by checking both firmware status and a BAR1 marker; `BCM_VK_NUM_TTY` compiles to zero when tty support is off.
