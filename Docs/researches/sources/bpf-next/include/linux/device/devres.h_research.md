# Research: sources/bpf-next/include/linux/device/devres.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device/devres.h`
- Purpose: managed resource API for device-bound allocations and cleanup.
- Important symbols/config: raw devres primitives (`devres_alloc/add/find/remove/release`), group APIs, managed allocation helpers (`devm_kmalloc`, `devm_kcalloc`, `devm_krealloc_array`, `devm_kstrdup`, per-cpu alloc, ioremap helpers), and action registration (`devm_add_action`, `devm_add_action_or_reset`).
- Dependencies/integration: tightly tied to `struct device` lifetime; used pervasively by drivers to simplify probe/remove cleanup.
- Risks/study notes: helper APIs frequently return `NULL` on overflow or allocation failure, and array helpers explicitly protect via `check_mul_overflow`. Actions are matched by both function and data pointer, so removal/reset logic depends on exact identity, not semantic equality.
