# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_srv_stat.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_srv_stat.c`
- Purpose: lock-avoidant status/notification reader for DMUB outbox1 messages.
- Important symbols/configuration: `dmub_srv_stat_get_notification()` reads a `union dmub_rb_out_cmd`, translates DMUB command types into a stable `dmub_notification`, updates only `outbox1_rb`, and writes the new hardware read pointer.
- Dependencies/integration/risk/study notes: depends on the outbox ring-buffer API and `dmub/inc/dmub_cmd.h` notification layouts. Risk is concurrency-sensitive by design: comments explicitly limit writable state, so any future reuse of shared fields here would violate the lockless contract.
