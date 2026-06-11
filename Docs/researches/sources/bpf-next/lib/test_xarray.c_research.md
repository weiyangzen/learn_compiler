# Research: sources/bpf-next/lib/test_xarray.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/test_xarray.c`
- Purpose: standalone kernel module selftest for the XArray core and advanced `xas_*` API, not a KUnit suite. `module_init(xarray_checks)` runs a very large battery and prints `tests_passed/tests_run`.
- Important symbols/config: `XA_BUG_ON` is locally redefined when `XA_DEBUG` is off so failures increment counters and dump state instead of hard-stopping immediately. `order_limit` and many branches depend on `CONFIG_XARRAY_MULTI`; allocation behavior also exercises `XA_FLAGS_ALLOC`.
- Dependencies: heavy use of `<linux/xarray.h>` internals plus locking/RCU (`xas_lock*`, `rcu_read_lock`, `XA_STATE[_ORDER]`), node helpers like `xa_head()`, `xa_to_node()`, `xa_delete_node()`, and scheduling via `schedule()`.
- Integration role: regression coverage for almost every visible XArray behavior here: load/store, marks, retries, shrink, reserve/release, cmpxchg, multi-order entries, alloc/cyclic alloc, find/iteration, movement APIs, range creation, splitting, workingset shadow nodes, and destroy semantics.
- Risks: this file reaches into implementation details, so internal refactors can break tests even if public behavior is unchanged; several paths are highly config-sensitive; some loops are intentionally huge (`check_multi_store_advanced()` comments “About 117 million tests”); correctness also depends on lock/RCU discipline.
- Study notes: the helper layering is useful to read first: `xa_mk_index()`, `xa_store_order()`, `xa_alloc_index()`, then the grouped `check_*` functions. The “advanced” multi-store helpers explicitly mimic page-cache call patterns, so they document expected XArray usage beyond toy tests.
