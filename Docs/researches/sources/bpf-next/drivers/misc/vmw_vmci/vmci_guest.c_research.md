# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_guest.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_guest.c`
- Purpose: guest personality PCI driver: probes VMware VMCI device, sets up MMIO/PIO transport, DMA buffers and notification bitmap, interrupt handling, hypervisor capability probing, guest context ID maintenance, and inbound/outbound datagram transport.
- Important symbols: `struct vmci_guest_device` holds mapped registers, DMA buffers, notification bitmap, and waitqueue; `vmci_send_datagram()` is the guest transport primitive guarded by `vmci_dev_spinlock`; `vmci_dispatch_dgs()` parses batches of inbound datagrams; interrupt handlers split datagram, notification bitmap, and DMA completion paths.
- Dependencies: uses `vmci_datagram_invoke_guest_handler`, `vmci_event_dispatch`, `vmci_dbell_scan_notification_entries`, `vmci_qp_guest_endpoints_exit`, PCI/DMA APIs, and module params for MSI/MSI-X control.
- Integration role: this file is the hardware-facing guest backend that makes datagrams, notifications, queue pairs, and context ID discovery work against the VMware virtual device.
- Risks: transport paths differ materially between MMIO/DMA and legacy I/O-port modes; inbound datagram parsing is buffer-boundary sensitive; global singleton state (`vmci_dev_g`, `vmci_pdev`, `vm_context_id`) means only one active guest device is assumed.
- Study notes: `vmci_get_vm_context_id()` lazily issues a hypercall-like datagram and caches the result; `vmci_guest_cid_update()` updates that cache on subscribed context-ID update events.
