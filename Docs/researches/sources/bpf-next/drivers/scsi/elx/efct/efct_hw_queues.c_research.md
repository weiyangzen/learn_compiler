# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_hw_queues.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_hw_queues.c`
Purpose: constructs and tears down the SLI queue topology, maps WQs to CPUs/interrupt vectors, and manages RQ-pair RX tracking/reposting.

Important symbols/configuration:
- `efct_hw_init_queues()` builds one EQ/WQ/CQ per configured vector, one MQ on vector 0, then a CQ set plus matching RQ set for MRQ operation.
- Constructors: `efct_hw_new_eq/cq/cq_set/mq/wq/rq_set()`.
- Destructors: `efct_hw_del_eq/cq/mq/wq/rq()`, `efct_hw_queue_teardown()`.
- CPU affinity: `efct_hw_map_wq_cpu()` uses `pci_irq_get_affinity()` to bind CPUs to `hw_wq[]`.
- RX path helpers:
  - `efct_hw_rqpair_process_rq()` parses RCQEs, pulls tracked `efc_hw_sequence`, fills lengths/fcfi, then calls `efct_unsolicited_cb()`.
  - `efct_hw_rqpair_put()`/`efct_hw_rqpair_sequence_free()` repost paired header/payload buffers and update `rq_tracker`.

Dependencies:
- Uses SLI queue alloc APIs (`sli_queue_alloc`, `sli_cq_alloc_set`, `sli_fc_rq_set_alloc`, `sli_rq_write`).
- Hands completed sequences to `efct_unsol.c`.
- Relies on `hw->config` and arrays defined in `efct_hw.h`.

Integration role:
- This file is the bridge between abstract queue counts in `efct_hw` and concrete SLI resources, plus the ingress path for unsolicited FCP/BLS frames.

Risks:
- `efct_hw_rqpair_process_rq()` returns `-EIO` on several RQ async statuses after partial recovery; callers need to tolerate that.
- RQ tracker correctness depends on matched header/payload queue indices; corruption here misroutes frames.
- Cleanup on partial queue-set allocation is coarse and depends on higher-level teardown.

Study notes:
- Understand the distinction between logical `hw_rq` objects and the two raw SLI queues (`hdr`, `data`) each one owns.
- The CQ set plus MRQ setup is what enables parallel RX scaling across EQs.
