# Research: sources/bpf-next/drivers/s390/block/scm_blk.h

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/scm_blk.h`
- Purpose: shared definitions for the SCM block driver and its SCM bus wrapper.
- Important symbols/config: `struct scm_blk_dev`, `struct scm_request`, `SCM_NR_PARTS`, `SCM_QUEUE_DELAY`, `to_aobrq`, logging helpers `SCM_LOG*`.
- Dependencies/integration: couples blk-mq state with `struct scm_device` and EADM AOB/AIDAW types; declares the entry points used by `scm_drv.c`.
- Risks/study notes: header exposes driver-private fields like `rq` and `finished_requests`; consumers must keep these in sync with the implementation or requeue/completion paths will drift.
