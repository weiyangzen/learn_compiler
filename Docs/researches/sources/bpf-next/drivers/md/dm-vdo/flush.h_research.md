# Research: sources/bpf-next/drivers/md/dm-vdo/flush.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/flush.h`
Purpose: public interface for the flusher subsystem and the lightweight `vdo_flush` request object. Important symbols: `struct vdo_flush` with completion, bio list, wait-queue link, and `flush_generation`; prototypes for create/free/launch/drain/resume/complete helpers. Dependencies/integration: consumed by VDO core code that receives flush/FUA bios and by admin-state orchestration. Risks/study notes: this header exposes only the request shape, not `struct flusher`, so most invariants remain internal to `flush.c`.
