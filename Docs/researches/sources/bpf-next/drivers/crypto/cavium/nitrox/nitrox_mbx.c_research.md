# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_mbx.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_mbx.c`
Purpose: PF-side SR-IOV mailbox handling between PF and VFs. Important symbols: mailbox type/opcode enums, `struct pf2vf_work`, `nitrox_pf2vf_mbox_handler()`, `pf2vf_send_response()`, `nitrox_mbox_init()/cleanup()`. Dependencies: mailbox CSR macros, workqueues, `struct nitrox_vfdev`/`ndev->iov` state from `nitrox_dev.h`, interrupt enable/disable helpers. Integration role: decodes VF requests from mailbox interrupt bits, defers response work, updates VF visible state (`nr_queues`, `__NDEV_READY`, chip/vf ids, microcode info). Risks/study notes: request validation is minimal; work is queued per interrupt bit with `GFP_ATOMIC` allocations that may drop messages on OOM; shared `vfdev->msg`/`ring` fields are overwritten before worker runs, so multiple rapid messages for one VF/ring need careful race analysis.
