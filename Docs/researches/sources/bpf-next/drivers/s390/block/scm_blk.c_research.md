# Research: sources/bpf-next/drivers/s390/block/scm_blk.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/scm_blk.c`
- Purpose: blk-mq front-end for s390 Storage Class Memory, batching multiple requests into one EADM AOB operation.
- Important symbols/config: module params `nr_requests` and `nr_requests_per_io`; global request pool `inactive_requests`; `scm_request_prepare/start/requeue/finish`; `scm_blk_request`; `scm_blk_dev_setup`.
- Dependencies/integration: depends on `asm/eadm.h` AOB/MSB/AIDAW structures, blk-mq, mempool-backed AIDAW allocation, and `scm_drv.c` for device registration/IRQ completion.
- Risks/study notes: visible device-name cap is 702 disks (`scma..scmzz`); batching logic is sensitive to `nr_requests_per_io <= 64`; write-prohibit transitions requeue in-flight work; in the visible code `bdev->rq` is never initialized before `blk_mq_kick_requeue_list(bdev->rq)`.
