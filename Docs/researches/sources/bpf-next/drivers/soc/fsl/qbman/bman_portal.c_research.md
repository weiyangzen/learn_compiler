# Research: sources/bpf-next/drivers/soc/fsl/qbman/bman_portal.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_portal.c`
- Purpose: platform driver for DPAA1 BMan portals, assigning portals to CPUs, creating affine portals, handling CPU hotplug affinity changes, and optionally performing post-kexec cleanup.
- Important symbols: `affine_bportals[]`, `portal_cpus`, `__bman_portals_probed`; `bman_portal_probe()` maps CE/CI resources, assigns a CPU, initializes the portal via `init_pcfg()`, and on first full probe may drain all pools if cleanup is required.
- Dependencies/integration: waits for `bman_ccsr` via `bman_is_probed()`; uses `bman_create_affine_portal()` from `bman.c`; registers CPU hotplug callbacks with `cpuhp_setup_state_nocalls()`.
- Risks: CPU assignment is first-zero in a global cpumask, so portal-to-CPU mapping is order-dependent; if more portals than CPUs exist, extras are left unassigned; cleanup drains all `BM_POOL_MAX` pools, which is intrusive but intentional for stale hardware state.
- Study notes: resource 0/1 are interpreted as CE/CI portal mappings using `DPAA_PORTAL_CE/CI`.
