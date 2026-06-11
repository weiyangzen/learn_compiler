# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sp.h

Source group: `group-002410-b1d4d8350575`
Grouped report: `Docs/researches/groups/group-002410-b1d4d8350575_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sp.h`
Purpose: declares the slow-path object model and callback contracts used by `bnx2x_sp.c`. It defines the public flags, state enums, request parameter structs, per-feature objects, and init/configuration APIs for classification, multicast, RSS, queue state, function state, and credit pools.

Important symbols/configuration: `RAMROD_*` bits define execution semantics (`COMP_WAIT`, `DRV_CLR_ONLY`, `RESTORE`, `CONT`, `RETRY`); `bnx2x_raw_obj` captures common ramrod metadata and pending-state handling. `bnx2x_vlan_mac_obj`, `bnx2x_mcast_obj`, `bnx2x_rss_config_obj`, `bnx2x_queue_sp_obj`, and `bnx2x_func_sp_obj` are all callback-driven stateful objects. Header enums encode the state machines (`bnx2x_q_state`, `bnx2x_func_state`), update bitfields (`BNX2X_Q_UPDATE_*`, `BNX2X_F_UPDATE_*`), and command types (`bnx2x_vlan_mac_cmd`, `bnx2x_mcast_cmd`, queue/function commands). Credit partitioning macros such as `PF_MAC_CREDIT_E2()` and `PF_VLAN_CREDIT_E2()` show that PF/VF resource sharing is computed here, not hidden in implementation.

Dependencies/integration role: this header binds the slow-path implementation to the rest of the driver through opaque forward declarations (`struct bnx2x`, `struct eth_context`) plus HSI-sized fields/macros like `T_ETH_INDIRECTION_TABLE_SIZE`, `MAX_TRAFFIC_TYPES`, and `dma_addr_t`. It is effectively the ABI between generic driver control flows and per-feature slow-path engines; init routines populate function pointers so upper layers can treat different chip generations uniformly.

Risks: the API surface is callback-heavy and stateful, so misuse can silently violate invariants even when types match. Several comments document non-obvious semantics, for example zero-length multicast lists meaning “continue pending work”, `RAMROD_RETRY` requiring sleepable context, and `afex_rdata` needing separate storage because AFEX updates may overlap other function ramrods. Study notes: read this header as the map for the `.c` file; focus on object fields that are mutated across async completions (`pending`, `next_state`, registry sizes, credit pools), because those are the invariants the implementation is trying to preserve.
