# Research: sources/bpf-next/drivers/virt/fsl_hypervisor.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/fsl_hypervisor.c`
- Purpose: Freescale hypervisor management driver exposing partition control ioctls, doorbell event delivery, shutdown handling, and failover notifications.
- Important symbols: ioctl handlers (`ioctl_restart/status/start/stop/memcpy/doorbell/dtprop`), doorbell queue machinery (`struct doorbell_queue`, `fsl_hv_read/poll/open/close`), ISR set (`fsl_hv_isr`, `fsl_hv_state_change_isr/thread`, `fsl_hv_shutdown_isr`), notifier APIs `fsl_hv_failover_register/unregister()`.
- Dependencies/integration: uses Freescale hypercalls from `asm/fsl_hcalls.h`, device tree discovery of doorbell nodes, miscdevice `fsl-hv`, and blocking notifier chain for state-change consumers.
- Risks: `ioctl_memcpy()` pins user pages and constructs an aligned SG list manually; correctness depends on page-count/offset math. Doorbell queues are fixed-size ring buffers and silently drop events when full. IRQ setup is DT-driven and tolerant of malformed nodes by skipping them.
- Study notes: this driver has both userspace ABI and kernel callback surfaces; the most unusual part is using a read interface as a stream of doorbell IDs.
