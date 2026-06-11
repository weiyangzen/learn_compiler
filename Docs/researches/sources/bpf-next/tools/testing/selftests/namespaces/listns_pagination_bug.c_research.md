# Research: sources/bpf-next/tools/testing/selftests/namespaces/listns_pagination_bug.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_pagination_bug.c`
- Purpose: minimal reproducer for a filtered-pagination `listns()` bug that previously caused KASAN out-of-bounds access.
- Important symbols/config: `req.ns_type = CLONE_NEWUSER`, first batch of 3 IDs, then `req.ns_id = first_batch[2]` for the continuation call; comments name `lookup_ns_id_at()`/`do_listns()` as the buggy path.
- Dependencies/integration: uses `setup_userns()` to manufacture multiple user namespaces and `sys_listns()` to hit the paginated lookup path.
- Risks/study notes: assertions are intentionally light; the key property is “second paginated call does not crash/fail.” Child readiness signaling writes an uninitialized byte, which is harmless here but sloppy.
