# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/dmub_srv_stat.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/dmub_srv_stat.h`
- Purpose: declares the notification/stat path that can be called without taking DAL/DC locks.
- Important symbols: `dmub_srv_stat_get_notification(struct dmub_srv *, struct dmub_notification *)`.
- Integration role: read-side helper for polling or draining DMUB outbox notifications with tighter concurrency constraints than the main service API.
- Risks/study notes: the header’s own comment narrows what state may be touched; callers should treat this as a constrained lockless side interface, not a general DMUB access path.
