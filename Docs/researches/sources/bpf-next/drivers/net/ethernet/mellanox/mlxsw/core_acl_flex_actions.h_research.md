# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.h

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.h`
- Purpose: public interface for the flexible ACL action framework.
- Important symbols: `struct mlxsw_afa_ops` defines the hardware/backend hooks for KVDL sets, forwarding entries, counters, mirrors, policers, and samplers; `mlxsw_afa_create()` / `destroy()` manage the global context; `mlxsw_afa_block_*()` manages per-rule chains.
- API surface: append helpers mirror the action types implemented in the `.c` file, including drop/trap/mirror/fwd/VLAN/QoS/counter/FID/ignore/mcrouter/IP/L4 port/police/sampler.
- Integration role: callers supply platform-specific allocation/programming callbacks and use the block API to assemble encoded action programs without touching raw action layouts.
- Risks: `mlxsw_afa_cookie_lookup()` explicitly requires RCU-safe use from callers; `dummy_first_set` alters first-set semantics and matters for any code using `mlxsw_afa_block_first_kvdl_index()`; append helpers may allocate backing resources before later encoding steps fail, so error unwinding depends on the block resource list.
- Study notes: treat this header as the contract and the `.c` file as the reference implementation of its ownership rules.
