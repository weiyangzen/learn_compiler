# Research: sources/bpf-next/drivers/scsi/arm/queue.h

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/queue.h`
- Purpose: Public queue API for the `fas216` command scheduler.
- Important symbols/config: `Queue_t` layout, enqueue macros `queue_add_cmd_ordered()` and `queue_add_cmd_tail()`, and removers for FIFO, exclusion mask, target/lun/tag, target-wide purge, target/lun probe, and exact command removal.
- Dependencies/integration: included by `fas216.h`; the ordered-enqueue macro special-cases `REQUEST_SENSE`, which is why `fas216_std_done()` can requeue automatic sense requests with priority.
- Risks/study notes: the public contract says nothing about capacity, but the implementation is fixed-size; because the queue is command-pointer based, callers must ensure command lifetime outlives queue residency.
