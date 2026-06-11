# Research: sources/bpf-next/drivers/base/devres.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/devres.c`
- Purpose: managed device-resource infrastructure (`devm_*`) plus grouping and custom action support.
- Important symbols: low-level APIs `devres_add/find/remove/release/release_all`, grouping APIs `devres_open_group()/close/remove/release_group()`, custom action APIs `__devm_add_action()`, `devm_release_action()`, and allocation helpers like `devm_kmalloc()`, `devm_krealloc()`, `devm_get_free_pages()`, `__devm_alloc_percpu()`.
- Internal model: each managed resource is a `struct devres` containing a `devres_node`, release callback, and aligned payload; resources live on `dev->devres_head` under `dev->devres_lock`.
- Dependencies: driver core `struct device`, tracing (`trace_devres_log`), slab/percpu/page allocators, and optional `CONFIG_DEBUG_DEVRES` logging.
- Integration role: called from unbind paths (`devres_release_all()` is used in `dd.c`) to unwind driver allocations in reverse order, reducing probe/remove error-path boilerplate across the tree.
- Risks / study notes: order matters heavily because release runs in reverse registration order; `devm_krealloc()` swaps the list node in place so teardown order is preserved; groups are implemented with marker nodes rather than nested containers; some helpers intentionally do not call the resource release callback (`devres_destroy()`), only free the wrapper.
