# Research: sources/bpf-next/net/smc/smc_core.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_core.c`
Purpose: central SMC transport lifecycle code for link groups (`smc_link_group`), links (`smc_link`), connections, buffer allocation/reuse, failover, teardown, and generic-netlink state dumps.

Important symbols/config:
- Global registries: `smc_lgr_list`, `lgr_cnt`, `lgrs_deleted`.
- Lifetime/cleanup: `smc_lgr_create`, `smc_lgr_free_work`, `__smc_lgr_terminate`, `smc_lgr_terminate_sched`, `smc_conn_free`.
- Connection registration: `smc_lgr_register_conn`, alert-token RB tree (`conns_all`), `smcr_lgr_conn_assign_link`.
- Buffer paths: `__smc_buf_create`, `smcr_buf_map_lgr`, `smcr_buf_reg_lgr`, `smc_buf_unuse`, `smc_rtoken_*`.
- Netlink dump helpers: `smc_nl_get_sys_info`, `smcr_nl_get_lgr`, `smcr_nl_get_link`, `smcd_nl_get_lgr`.

Dependencies/integration:
- Heavily orchestrates `smc_ib.*` for RDMA QP/PD/MR setup, `smc_llc.*` for link-control protocol, `smc_ism.*` for SMC-D DMB/VLAN/shutdown, `smc_wr.*` for WR rings, `smc_cdc.*` for cursor/CDC validation, and `smc_netlink.*` for observability.
- `smc_conn_create` decides reuse vs new link-group based on peer identity, VLAN, version, and capacity; this is the join point between handshake results (`smc_init_info`) and transport instantiation.

Risks:
- Concurrency is dense: spinlocks, rwlocks, rwsems, workqueues, tasklets, waitqueues, and refcounts interact; mistakes here would leak link groups or double-free links.
- Link failover (`smc_switch_conns`, `smcr_link_down`) mutates `conn->lnk` and send cursors mid-flight; correctness depends on `send_lock`, WR slot acquisition, and CDC validation.
- Buffer reuse keeps memory mapped across links and zeroes on release; registration/map error paths are complex and asymmetric between SMC-R and SMC-D.
- `smc_lgr_list.num` is incremented without visible locking in `smc_lgr_create`, so uniqueness relies on external serialization assumptions not shown here.

Study notes:
- Read in order: `smc_conn_create` -> `smc_lgr_create` -> `smcr_link_init` -> `smc_buf_create` -> teardown/failover paths.
- Track the two axes everywhere: SMC-R vs SMC-D, and v1 vs v2.
