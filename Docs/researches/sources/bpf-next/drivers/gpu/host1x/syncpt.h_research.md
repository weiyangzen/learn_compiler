# Research: sources/bpf-next/drivers/gpu/host1x/syncpt.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/syncpt.h`
Defines `host1x_syncpt_base`, `host1x_syncpt`, the embedded fence list and lock flag, plus inline helpers for validity, max-checking, client-managed policy, idle detection, and `host1x_syncpt_set_locked()`. Integration role: shared state contract between syncpoint, interrupt, channel, and timeout-recovery code. Study note: `locked` is the mechanism used to reject future submits after a failed/timed-out job on a syncpoint.
