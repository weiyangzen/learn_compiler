# Research: sources/bpf-next/fs/ocfs2/localalloc.h

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/localalloc.h`
- Purpose: public interface for local allocator lifecycle and bit-claim APIs.
- Important symbols/config: exports load/shutdown, sizing helpers, recovery entrypoints, decision helper `ocfs2_alloc_should_use_local()`, claim/free APIs, and the delayed re-enable worker.
- Dependencies/integration: used by suballocator, recovery, and extent-move code.
- Risks/study notes: header shows local alloc is optional/stateful and can be bypassed entirely depending on runtime geometry/state.
