# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_datagram.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_datagram.c`
- Purpose: implements host/guest VMCI datagram endpoint registration and message dispatch, including privilege enforcement, routing to host callbacks vs guest context queues, and delayed callback execution.
- Important symbols: `struct datagram_entry` is a host-side datagram endpoint resource; `vmci_datagram_dispatch()` is the main router; `dg_dispatch_as_host()` handles host-local and host-to-guest delivery; `vmci_datagram_invoke_guest_handler()` runs guest-received handlers; `vmci_datagram_create_handle{,_priv}` and `vmci_datagram_destroy_handle` manage endpoint resources.
- Dependencies: uses `vmci_resource_*` for handle lookup/lifetime, `vmci_route()` for route choice, `vmci_ctx_enqueue_datagram()` for guest delivery, `vmci_event_dispatch()` for hypervisor event datagrams, and `vmci_send_datagram()` for guest-to-hypervisor sends.
- Integration role: this is the message plane tying together host kernel clients, guest contexts, and hypervisor transport semantics.
- Risks: delayed host callbacks consume a bounded global queue (`VMCI_MAX_DELAYED_DG_HOST_QUEUE_SIZE`); privilege is attached to the full host handle but to context IDs for guest endpoints; synchronous host callbacks may run under calling context unless `run_delayed` or host-to-host special case applies.
- Study notes: the routing split is strict: hypervisor destinations only go through guest transport, and VM-to-VM traffic is blocked in host dispatch even if route selection reaches the host path.
