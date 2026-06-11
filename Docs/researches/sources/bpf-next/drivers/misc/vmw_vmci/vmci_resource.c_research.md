# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_resource.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_resource.c`
- Purpose: generic handle-to-resource registry with RCU lookup and kref/completion-based teardown, shared by datagrams, doorbells, and queue pairs.
- Important symbols: `vmci_resource_add/remove/by_handle/get/put`; `vmci_resource_find_id()` allocates non-reserved resource IDs; `vmci_resource_lookup()` matches by resource ID and permits wildcard context matching via `VMCI_INVALID_ID`.
- Dependencies: uses a global hashed table, RCU, spinlock, kref, and completion primitives.
- Integration role: common identity/lifetime substrate for multiple VMCI object classes so handles can be looked up uniformly from fast paths.
- Risks: lookup matches can succeed when either stored context or requested context is `VMCI_INVALID_ID`, which is intentional but broadens equality semantics; `vmci_resource_remove()` waits for outstanding references to drain before container destruction.
- Study notes: this file is the pattern for safe shared-resource lookup in the rest of the driver: RCU for readers, explicit unlink plus completion for teardown.
