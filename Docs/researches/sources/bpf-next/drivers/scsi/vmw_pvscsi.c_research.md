# Research: sources/bpf-next/drivers/scsi/vmw_pvscsi.c

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/vmw_pvscsi.c`
Purpose: Linux driver for VMware’s paravirtual SCSI controller, using shared rings plus MMIO commands/interrupts to communicate with the hypervisor.

Important symbols/configuration:
- Main state: `struct pvscsi_adapter`, per-command `struct pvscsi_ctx`, private SG container `struct pvscsi_sg_list`.
- MMIO helpers: `pvscsi_reg_read/write()`, `pvscsi_write_cmd_desc()`, `pvscsi_kick_*()`.
- Ring management: `pvscsi_allocate_rings()`, `pvscsi_setup_all_rings()`, `pvscsi_process_completion_ring()`, `pvscsi_process_msg_ring()`.
- Request lifecycle: `pvscsi_acquire_context()`, `pvscsi_queue_ring()`, `pvscsi_map_buffers()`, `pvscsi_complete_request()`, `pvscsi_release_context()`.
- Error handling and resets: `pvscsi_abort()`, `pvscsi_host_reset()`, `pvscsi_bus_reset()`, `pvscsi_device_reset()`, `pvscsi_reset_all()`.
- Probe/remove/shutdown: `pvscsi_probe()`, `pvscsi_remove()`, `pvscsi_shutdown()`.
- Module parameters: ring sizing, `cmd_per_lun`, MSI/MSI-X toggles, msg ring use, request-threshold coalescing.

Dependencies:
- PCI, DMA mapping/coherent allocation, Linux workqueues, SCSI host layer.
- Hardware ABI from `vmw_pvscsi.h`.

Integration role:
- Implements the guest-side half of VMware’s ring-based SCSI transport.
- Uses command descriptors for setup/reset/abort/config while normal I/O flows through request/completion rings.
- Supports optional message ring for hotplug-style events and optional driver-based request coalescing.

Risks:
- Ring indices and barriers are correctness-critical; completion/message processing assumes x86 strong ordering and only uses compiler `barrier()`.
- `pvscsi_probe()` error paths look fragile: `out_release_resources_and_disable` calls IRQ shutdown/resource release even when IRQs or host allocations may not yet exist.
- `pvscsi_allocate_rings()` can partially allocate multiple DMA regions; correctness depends on later cleanup.
- Abort/reset paths intentionally break normal context-to-request flow and must avoid later ring reuse races.

Study notes:
- Start with `pvscsi_queue_lck() -> pvscsi_queue_ring() -> pvscsi_kick_io()` and then `pvscsi_process_completion_ring()`.
- The distinction between control MMIO commands and shared-memory rings is the core architectural split.
- Message ring support is optional and dynamically probed.
