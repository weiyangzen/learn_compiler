# Research: sources/bpf-next/drivers/misc/vmw_vmci/Makefile

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/Makefile`
- Purpose: build rules for the VMware VMCI driver.
- Important configuration: `obj-$(CONFIG_VMWARE_VMCI) += vmw_vmci.o`; composite object includes `vmci_context.o`, `vmci_datagram.o`, `vmci_doorbell.o`, `vmci_driver.o`, `vmci_event.o`, `vmci_guest.o`, `vmci_handle_array.o`, `vmci_host.o`, `vmci_queue_pair.o`, `vmci_resource.o`, and `vmci_route.o`.
- Integration role: shows the VMCI subsystem is split into transport, routing, doorbells, datagrams, queue pairs, resources, and host/guest components, though their implementations are not visible here.
- Study notes: for this subset, the main relevance is that VMCI is a multi-object subsystem, not a single-file helper, and `vmw_balloon.c` only touches its doorbell-facing API.
