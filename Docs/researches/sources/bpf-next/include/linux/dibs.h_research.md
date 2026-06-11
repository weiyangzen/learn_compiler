# Research: sources/bpf-next/include/linux/dibs.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dibs.h`
Purpose: large interface definition for DIBS, a “Direct Internal Buffer Sharing” fabric abstraction. It defines client/device contracts, data structures for shared buffers/events, and registration APIs.

Important symbols: `struct dibs_dmb`, `enum dibs_event_type/subtype`, `struct dibs_client_ops`, `struct dibs_dev_ops`, `struct dibs_dev`, `dibs_register_client()`, `dibs_dev_alloc()/add()/del()`, and helpers `dibs_set_priv()/dibs_get_priv()`. Dependencies include `struct device`, UUIDs, DMA addresses, spinlocks, and list management.

Integration role: clients register once and receive device add/remove/event/IRQ callbacks; device drivers implement the rich `dibs_dev_ops` table for buffer registration, remote reachability, synchronous writes, optional event signaling, and optional mapped remote buffers. Risks are substantial: IRQ-context callbacks, per-client indexing via `client->id`, fixed `MAX_DIBS_CLIENTS`, mixed deprecated VLAN fields, and comments that already flag confusing API pieces (`attach_dmb()` TODOs and stale “ism” wording).

Study notes: the header is effectively a subsystem spec; several comments are as important as the prototypes because they define ownership, lifetime, and callback context constraints.
