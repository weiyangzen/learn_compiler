# Research: sources/bpf-next/include/linux/page_owner.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_owner.h`
- Optional page-allocation provenance tracking interface.
- Important symbols/config: `page_owner_inited` static key, `page_owner_ops`, and wrappers for set/reset/split/copy/dump owner metadata plus migrate-reason tagging. Enabled by `CONFIG_PAGE_OWNER`.
- Dependencies/integration: implemented on top of `page_ext`; the static key keeps hot allocation/free paths cheap when disabled.
- Risks/study notes: all public wrappers are conditional fast paths, so callers should treat them as instrumentation hooks only, not as logic-bearing state transitions.
