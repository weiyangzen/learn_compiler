# Research: sources/bpf-next/include/linux/vmw_vmci_defs.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vmw_vmci_defs.h`
The main VMCI ABI/format definition header: MMIO register layout, capability/interrupt bits, resource IDs, error codes, protocol structs, queue-pair headers, datagram/event message formats, and queue-pointer helpers. Critical symbols include `struct vmci_handle`, `struct vmci_datagram`, `struct vmci_queue_header`, the IOCTL numbers, and inline helpers like `vmci_q_read_pointer()`, `vmci_qp_add_pointer()`, and `vmci_q_header_free_space()`. Integration spans hardware register programming, hypervisor messaging, user ABI, and queue synchronization; risks are explicit 32-bit/64-bit and endianness caveats (`vmci_q_set_pointer()` even notes big-endian issues), plus strong ABI coupling through packed/aligned message layouts.
