# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_queue_pair.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_queue_pair.c`
- Purpose: implements VMCI queue-pair allocation/attach/detach, host broker state machine, guest endpoint backing memory, queue buffer accessors, and quiesce/remap behavior.
- Important symbols: `struct vmci_qp` is the client-facing queue-pair object; `struct qp_broker_entry` tracks host-side broker state and guest memory mapping lifecycle; `enum qp_broker_state` encodes create/attach/shutdown x memory/no-memory; `vmci_qp_broker_alloc/set_page_store/detach/map/unmap` are the host broker core; `vmci_qpair_alloc/detach/enquev/dequev/peekv` are exported client APIs.
- Dependencies: uses contexts for ownership and cleanup, resources for handle allocation, routing for choosing host vs guest endpoint creation, guest transport for hypercalls, event subsystem for peer attach/detach notifications, and queue-header helpers from external VMCI definitions.
- Integration role: largest shared subsystem after contexts; it bridges guest memory-backed ring buffers, host broker bookkeeping, VMX compatibility modes, and local queue-pair cases.
- Risks: state machine complexity is high, especially around old/new VMX behavior, local queue pairs, host-created vs guest-created orientation swapping, and quiesce/unquiesce transitions; host access may fall back to saved headers when guest memory is unavailable; memory pinning/vmap/unmap paths must stay balanced.
- Study notes: there are effectively three layers here: guest endpoint allocation/hypercalls, host broker state, and generic queue read/write operations. Understanding attach orientation swap and `_MEM` vs `_NO_MEM` transitions is essential.
