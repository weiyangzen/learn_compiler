# Research: sources/bpf-next/include/kunit/resource.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kunit/resource.h`
- Purpose: core KUnit resource-lifetime API for test-managed allocations, named resources, and deferred cleanup actions.
- Important symbols/configuration: `struct kunit_resource` stores `data`, optional `name`, `free`, `kref`, list node, and `should_kfree`; `kunit_add_resource()`, `kunit_alloc_resource()`, `kunit_find_resource()`, `kunit_destroy_resource()`, `kunit_remove_resource()` manage attachment to `test->resources`; `kunit_add_action*()` provides generic deferred callbacks; `KUNIT_DEFINE_ACTION_WRAPPER()` avoids unsafe function-pointer casting under CFI.
- Dependencies/integration: depends on `struct kunit` from `kunit/test.h`, kernel refcount/list/spinlock/slab APIs, and the `test->lock`/`test->resources` fields for concurrency-safe lookup/removal.
- Risks: callers must balance `kunit_find_*()` / `kunit_alloc_and_get_resource()` with `kunit_put_resource()`; `kunit_alloc_resource()` and `kunit_alloc_and_get_resource()` return `NULL` on add/init failure without freeing the freshly allocated wrapper in this header, so cleanup responsibility is in the hidden implementation; named resources are required to be unique per test.
- Study notes: resource lookups iterate in reverse registration order; freeing is two-stage via kref and `should_kfree`, which lets user `free()` release payload without necessarily freeing the wrapper.
