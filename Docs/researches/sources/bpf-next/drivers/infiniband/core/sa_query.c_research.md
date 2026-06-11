# Research: sources/bpf-next/drivers/infiniband/core/sa_query.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/sa_query.c`
Purpose: Subnet Administration query engine for path, service, multicast-member, GUID info, and class-port-info records, with both MAD transport and optional local-service netlink resolution path.

- Important symbols: exported APIs `ib_sa_register_client()`, `ib_sa_unregister_client()`, `ib_sa_cancel_query()`, `ib_init_ah_attr_from_path()`, `ib_sa_path_rec_get()`, `ib_sa_service_rec_get()`, `ib_sa_mcmember_rec_query()`, `ib_sa_guid_info_rec_query()`, `ib_sa_init()` / `ib_sa_cleanup()`, plus pack/unpack helpers `ib_sa_pack_path()`, `ib_sa_unpack_path()`, `ib_sa_pack_service()`, `ib_sa_unpack_service()`.
- Wire-format schema: large descriptor tables (`path_rec_table`, `opa_path_rec_table`, `mcmember_rec_table`, `ib_classport_info_rec_table`, `opa_classport_info_rec_table`, `guidinfo_rec_table`, `service_rec_table`) define exact SA MAD payload layouts and drive `ib_pack()`/`ib_unpack()`.
- Core mechanics: `alloc_mad()` acquires cached SM AH state and allocates an SA MAD; `send_mad()` allocates query IDs in XArray `queries`, arms retry/timeout, and chooses between netlink local-service resolution and direct MAD send; `send_handler()` and `recv_handler()` complete and release queries.
- Dependencies: MAD agent subsystem, XArray, workqueues, RDMA netlink local service, path/GID/AH helpers, OPA conversion helpers, and client/device registration.
- Integration role: central control plane for RDMA address and service discovery. `ib_init_ah_attr_from_path()` also turns returned path records into usable AH attributes for packet routing.
- Risks: heavy lifetime complexity across XArray IDs, MAD send buffers, local-service timeout list, and callback ownership; local-service path mutates `mad_buf->context[1]`; class-port-info retry logic is async and port-state-driven.
- Study notes: this file is the main consumer of `packer.c`. The IB versus OPA dual-format support is explicit: record type decides which descriptor table and query mode are used.
