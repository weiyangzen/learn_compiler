# Research: sources/bpf-next/include/linux/list_nulls.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/list_nulls.h`
- Purpose: `hlist` variant whose terminator is a tagged non-NULL “nulls marker” rather than `NULL`, commonly used by lockless hash tables to detect bucket changes/restarts.
- Important symbols: `NULLS_MARKER`, `is_a_nulls`, `get_nulls_value`, `struct hlist_nulls_head/node`, add/delete helpers, and typed traversal macros.
- Dependencies/integration: depends on pointer alignment and `READ_ONCE`/`WRITE_ONCE`; integrates with lockless lookup schemes that compare terminal marker values after traversal.
- Risks/study notes: consumers must never treat a nulls marker as a real node; deletion only poisons `pprev`, not `next`, so unhashed-state checks rely on the documented helper APIs.
