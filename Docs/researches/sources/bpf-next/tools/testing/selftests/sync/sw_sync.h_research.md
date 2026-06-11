# Research: sources/bpf-next/tools/testing/selftests/sync/sw_sync.h

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sw_sync.h`
Purpose: userspace abstraction header for software sync timelines and fences used by sync selftests. Important symbols: creation/validation/increment/destruction APIs for timelines and fences. Dependencies/integration: meant for test code, not production; comments explicitly say sw_sync should not ship in production kernels. Risks/study notes: interface-only file here; actual implementation is elsewhere, so this header is the ABI contract visible in this subset.
