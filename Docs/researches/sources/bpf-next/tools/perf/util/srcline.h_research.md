# Research: sources/bpf-next/tools/perf/util/srcline.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/srcline.h`
- Purpose: exported contract for srcline lookup, caching trees, and inline frame lists.
- Important symbols/config: `SRCLINE_UNKNOWN`, `MAX_INLINE_NEST`, `struct inline_list`, `struct inline_node`, plus APIs for srcline tree insertion/find/delete and inline tree insertion/find/delete.
- Dependencies/integration: bridges DSO/symbol layers to callers that cache resolved source metadata in RB trees.
- Risks/study notes: comments explicitly assign ownership transfer on tree insertion; callers must respect `zfree_srcline()` semantics because not every returned string is heap memory.
