# Research: sources/bpf-next/drivers/staging/vme_user/vme.c

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme.c`
- Core VME bus/framework implementation: owns bus registration (`vme_bus_type`, `vme_register_bridge`, `vme_register_driver`), generic resource lifecycle for master/slave/DMA/location-monitor objects, and exported helper API that backend bridge drivers plug into.
- Important symbols: `find_bridge()` resolves a generic `vme_resource` back to its parent `vme_bridge`; `vme_*_request/set/get/free` wrap backend ops from `struct vme_bridge`; `vme_check_window()` validates address-space bounds; `vme_irq_*` and error-handler registration provide shared interrupt/error plumbing; `vme_master_mmap_prepare()` exposes master windows through `mmap_action_simple_ioremap`.
- Dependencies/integration: depends on `vme.h` public API and `vme_bridge.h` backend contract; bridge drivers such as `vme_fake.c` and `vme_tsi148.c` populate resource lists and function pointers consumed here; user-facing code (`vme_user.c`) calls these exports. Risks/study notes: many paths dereference `bridge` after `find_bridge()` without guarding invalid `resource`; `statid` is not range-checked in `vme_irq_request/free/handler`, so callback array indexing can go out of bounds; error-handler and bus lists rely on coarse external locking, so concurrency assumptions are worth tracing before changes.
