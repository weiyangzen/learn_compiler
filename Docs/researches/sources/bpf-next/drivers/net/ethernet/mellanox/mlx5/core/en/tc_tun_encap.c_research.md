# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_encap.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_encap.c`
Purpose: shared-object manager for tunnel encapsulation/decapsulation resources, route tracking, and reoffload when neighbor/FIB state changes. Key symbols: `mlx5e_encap_entry`, `mlx5e_decap_entry`, `mlx5e_route_entry`, `mlx5e_tc_tun_encap`, attach/detach helpers, encap/decap hash/equality logic, FIB notifier plumbing, and reoffload paths that move flows between slow path and hardware encap rules. Dependencies/integration: sits between parsed TC flows and tunnel/header builders, using eswitch resource tables, route/neigh notifications, workqueues, RCU, and tracepoints; it also cooperates with mod-hdr attachment and VF/internal-port tunnel rewrites. Risks/study notes: concurrency is the dominant concern here (`encap_tbl_lock`, `route_lock`, RCU iteration, completions, refcounts, route-update work), and failure handling is deliberately conservative by invalidating encap and falling back to slow path before reoffload.
