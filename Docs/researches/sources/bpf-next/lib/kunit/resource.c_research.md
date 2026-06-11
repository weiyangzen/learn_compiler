# Research: sources/bpf-next/lib/kunit/resource.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/resource.c`
- Purpose: core KUnit managed-resource implementation plus deferred action helpers built on top of the same resource list.
- Important symbols/configuration: `__kunit_add_resource()`, `kunit_remove_resource()`, `kunit_destroy_resource()`, `kunit_add_action()`, `kunit_add_action_or_reset()`, `kunit_remove_action()`, `kunit_release_action()`, internal `struct kunit_action_ctx`.
- Dependencies/integration: uses `kref`, test-local resource lists protected by `test->lock`, and `kunit_find_resource()` from the wider KUnit API.
- Risks/study notes: action removal works by nulling `res->free` before removal, so the callback is skipped; release runs the callback immediately by dropping the final reference. Matching is `(function, ctx)` pair-based and only removes one matching resource per call.
