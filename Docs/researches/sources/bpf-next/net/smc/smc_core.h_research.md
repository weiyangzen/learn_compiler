# Research: sources/bpf-next/net/smc/smc_core.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_core.h`
Purpose: shared transport data model and public core API for SMC connections, link groups, links, buffers, init metadata, and helpers.

Important symbols/config:
- Capacity constants: `SMC_RMBS_PER_LGR_MAX`, `SMC_CONN_PER_LGR_*`, `SMC_LINKS_PER_LGR_MAX`, `SMCR_MAX_SEND_WR_DEF`, `SMCR_MAX_RECV_WR_DEF`.
- Core structs: `smc_link`, `smc_buf_desc`, `smc_link_group`, `smc_init_info`, `smc_init_info_smcrv2`.
- State enums: `smc_lgr_role`, `smc_link_state`, `smc_lgr_type`, `smcr_buf_type`, `smc_llc_flowtype`.
- Inline helpers encode important invariants: `smc_lgr_find_conn`, `smc_conn_lgr_valid`, `smc_link_usable`, `smc_link_sendable`, `smc_link_active`, `smc_gid_be16_convert`.

Dependencies/integration:
- Includes both RDMA (`ib_verbs.h`) and SMC control headers, so it is the ABI surface binding core, IB, LLC, and CLC layers together.
- Public prototypes expose lifecycle, failover, buffer mapping, netlink dumps, and init/exit functions used across the subsystem.

Risks:
- `smc_link_group` is a large tagged union with transport-specific state mixed into a common lifetime object; reviewers need to verify every `is_smcd` branch.
- `smc_buf_desc` overlays SMC-R and SMC-D fields via union; incorrect path selection would corrupt ownership or DMA metadata.

Study notes:
- This header is the best map of subsystem responsibilities.
- The inline sendability distinction matters: `usable` permits receive-side use during activation, `sendable` additionally requires QP `IB_QPS_RTS`.
