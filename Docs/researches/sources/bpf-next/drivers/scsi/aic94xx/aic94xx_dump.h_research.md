# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_dump.h

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_dump.h`
Purpose: public wrapper for the dump hooks with zero-cost stubs when `ASD_DEBUG` is off. Important symbols are `asd_dump_seq_state()` and `asd_dump_frame_rcvd()`, either declared or compiled away as static inline no-ops. Dependency/integration role is straightforward: call sites can stay unconditional without introducing ifdefs. Study note: this file is purely configuration plumbing, but it preserves a stable call surface between debug and non-debug builds.
