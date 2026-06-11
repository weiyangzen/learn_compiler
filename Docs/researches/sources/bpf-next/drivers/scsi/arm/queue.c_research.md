# Research: sources/bpf-next/drivers/scsi/arm/queue.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/queue.c`
- Purpose: Fixed-capacity SCSI command queue utility used by `fas216` for issue and disconnected-command lists.
- Important symbols/config: `Queue_t` owns a used list, free list, and spinlock; `queue_initialise()` preallocates `NR_QE = 32` `QE_t` elements; `__queue_add()` supports head insertion for `REQUEST_SENSE`; removal helpers select by FIFO order, target/lun/tag, exclusion bitset, or exact command pointer.
- Dependencies/integration: used directly by `fas216` to manage pending, disconnected, and reset/sense scheduling around disconnect/reselect semantics.
- Risks/study notes: `queue_remove_all_target()` deletes while iterating with `list_for_each`, which is not the safe Linux pattern for removal and can skip entries or corrupt iteration; queue capacity is hard-limited to 32 commands, so enqueue failure is a real runtime path; debug magic values help catch free/used list misuse.
