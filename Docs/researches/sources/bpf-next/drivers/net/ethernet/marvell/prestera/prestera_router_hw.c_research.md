# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router_hw.c

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router_hw.c`
- Purpose: hardware-facing router state manager for Prestera. It owns virtual routers (`prestera_vr`), RIF entries, neighbor/nexthop-group caches, and FIB nodes, then programs corresponding HW objects through `prestera_hw_*` calls.
- Important symbols: three `rhashtable_params` tables for `fib_ht`, `nh_neigh_ht`, and `nexthop_group_ht`; `PRESTERA_NHGR_UNUSED`, `PRESTERA_NHGR_DROP`, and `PRESTERA_NH_ACTIVE_JIFFER_FILTER`; refcounted alloc/free pairs such as `prestera_vr_get/put`, `prestera_nexthop_group_get/put`, and explicit create/destroy for RIF/FIB entries.
- Dependencies: Linux list/rhashtable/refcount/jiffies APIs plus driver-local hardware entry points like `prestera_hw_vr_create`, `prestera_hw_rif_create`, `prestera_hw_nh_group_create`, `prestera_hw_nh_entries_set`, and `prestera_hw_lpm_add/del`.
- Integration role: bridges higher-level router objects to switch ASIC programming. `prestera_nh_neigh_set()` propagates neighbor updates into all attached nexthop groups, and FIB create/destroy attaches LPM programming to VR and nexthop-group lifetimes.
- Risks: `prestera_router_hw_init()` returns `0` even on hashtable init failure, which can mask partial-init failure; `prestera_rif_entry_find()` builds normalized key `lk` but compares original `k`, so key canonicalization is ineffective; most alloc/create failures return `NULL` instead of errno except some `ERR_PTR` paths, so callers must know which convention each API uses; HW cache anti-jitter logic intentionally serves stale nexthop-group activity for a time window.
- Study notes: the comment diagram at top is accurate to code structure: VR/RIF are ingress context, FIB is exit, and nexthop groups are shared egress objects keyed by up to `PRESTERA_NHGR_SIZE_MAX` neighbor cookies.
