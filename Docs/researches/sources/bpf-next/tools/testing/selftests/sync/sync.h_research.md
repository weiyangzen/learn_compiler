# Research: sources/bpf-next/tools/testing/selftests/sync/sync.h

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync.h`
Purpose: public interface for the sync helper layer used by the tests. Important symbols/config: fence status constants `FENCE_STATUS_ERROR/ACTIVE/SIGNALED` and prototypes for wait/merge/introspection helpers. Dependencies/integration: included by every sync test source and paired with `sync.c`. Risks/study notes: header only exposes generic sync helpers; sw_sync timeline/fence helpers live in the unseen `sw_sync.h`.
