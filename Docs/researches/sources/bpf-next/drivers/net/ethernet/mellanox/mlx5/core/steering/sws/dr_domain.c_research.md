# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_domain.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_domain.c`
- Purpose: creates/destroys SWS domains, discovers capabilities, allocates core resources, caches vport caps, and manages peer domains plus checksum-recalc helper tables.
- Important symbols: `mlx5dr_domain_create()/destroy()`, `dr_domain_caps_init()`, `dr_domain_init_resources()`, `mlx5dr_domain_get_vport_cap()`, `mlx5dr_domain_get_recalc_cs_ft_addr()`, `mlx5dr_domain_set_peer()`.
- Dependencies: device capability queries, PD/UAR allocation, ICM pools, send ring, modify-header pattern/arg managers, debug dump init, xarrays for vports/definers/peers/checksum tables.
- Integration role: top-level object for all SWS resources; tables, actions, definers, send ring, and device-memory pools hang off the domain.
- Risks: domain type support is capability-gated and format-version-sensitive; peer-domain refs are manually managed in an xarray; cached vport caps are populated lazily and can race into `-EBUSY` retry logic.
- Study notes: capability initialization separates generic device caps from FDB-specific eswitch/vport caps; resource teardown order mirrors creation and matters because hardware sync happens before destruction.
