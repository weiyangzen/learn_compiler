# Research: sources/bpf-next/drivers/xen/xen-pciback/pciback_ops.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/pciback_ops.c`
- Purpose: handles active PCI operations requested by frontend guests over shared memory/event channels, including config-space access and MSI/MSI-X control.
- Important symbols: `xen_pcibk_control_isr`, `xen_pcibk_reset_device`, MSI/MSI-X helpers, `xen_pcibk_test_op_pending`, `xen_pcibk_do_one_op`, `xen_pcibk_handle_event`, `xen_pcibk_guest_interrupt`.
- Operation flow: event IRQ sets `_EOI_pending`, schedules `op_work` when `_XEN_PCIF_active` is set, copies `sh_info->op`, resolves guest-visible BDF to host `pci_dev`, executes command, writes result back, clears active flag, and notifies the frontend.
- Dependencies: shared info/ring flags from Xen PCI ABI, request IRQ/free IRQ, PCI MSI/MSI-X APIs, config-space helpers declared in `pciback.h`.
- Integration role: this is the runtime service path after xenbus attachment; `pci_stub.c` prepares/owns devices, backend topology maps BDFs, and this file performs guest-requested actions on them.
- Interrupt emulation: fake INTx handler support is controlled through `xen_pcibk_dev_data` flags; handler can stop ACKing when it detects an unshared IRQ line.
- Risks: correctness depends on bit/EOI memory ordering and exact flag transitions; MSI/MSI-X transitions interact with fake IRQ handler state; malformed or stale frontend state can produce device-not-found / partial cleanup scenarios.
- Study notes: trace `_XEN_PCIF_active`, `_PDEVF_op_active`, and `_EOI_pending` together; those bits define the backend request engine’s synchronization.
