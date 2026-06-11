# Research: sources/bpf-next/net/smc/smc_ib.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_ib.c`
Purpose: RDMA/InfiniBand integration layer for SMC-R: device discovery, port/GID selection, CQ/QP/PD/MR management, DMA mapping/sync, route lookup, and device netlink dumps.

Important symbols/config:
- Global device registry: `smc_ib_devices`; per-host identifier `local_systemid`.
- QP state transitions: `smc_ib_modify_qp_init`, `smc_ib_modify_qp_rtr`, `smc_ib_modify_qp_rts`, `smc_ib_modify_qp_error`.
- Device bring-up: `smc_ib_setup_per_ibdev`, `smc_ib_add_dev`, `smc_ib_remove_dev`, `smc_ib_global_event_handler`.
- GID/route selection: `smc_ib_determine_gid`, `smc_ib_find_route`, `smc_ib_gid_check`.
- DMA/MR helpers: `smc_ib_buf_map_sg`, `smc_ib_get_memory_region`, `smc_ib_sync_sg_for_{cpu,device}`.

Dependencies/integration:
- Called by `smc_core.c` during link creation and by LLC during alternate-link setup.
- Depends on `smc_wr.*` for CQ handlers and remembered QP state, and on `smc_pnet.*` for pnetid discovery.

Risks:
- Event handling is asynchronous and cross-layer: IB fatal/port/GID/QP events ultimately schedule SMC link teardown or add-link attempts.
- `smc_ib_determine_gid` mixes VLAN matching, GID type filtering, IPv4-mapped RoCEv2 logic, and route lookup; mis-selection here breaks connectivity in nontrivial ways.
- DMA/MR mapping assumes a single DMA address is required by protocol; the code rejects multi-entry mappings with `-EAGAIN`.

Study notes:
- Read device lifecycle first, then link setup helpers.
- `smc_ib_ready_link` is the key transition from allocated QP to receive-ready transport endpoint.
