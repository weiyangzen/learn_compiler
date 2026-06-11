# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_cmd.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_cmd.c`
Purpose: mailbox command transport for programming device contexts and querying hardware.

Important symbols: `hns_roce_cmd_mbox()` is the public entry, selecting event mode or polling mode and optionally honoring `hw->chk_mbox_avail()`. `__hns_roce_cmd_mbox_wait()` allocates a token/context, posts the mailbox, waits up to `HNS_ROCE_CMD_TIMEOUT_MSECS`, and completes via `hns_roce_cmd_event()`. `hns_roce_cmd_init()/cleanup()` manage the DMA pool used for 4 KiB mailbox buffers. `hns_roce_cmd_use_events()/use_polling()` switch modes.

Dependencies: device-specific hardware ops `post_mbox`, `poll_mbox_done`, optional `chk_mbox_avail`; DMA pool API; semaphores/spinlocks/completions.

Integration role: central control-plane path used by create/destroy/query operations across CQ/QP/MR/SRQ/etc.

Risks/study notes: `context->busy = 0` after completion/error is not protected by the same lock used for free-list traversal, so reasoning about reuse depends on semaphore limits and token checking. Timeout returns `-EBUSY`, not `-ETIMEDOUT`. DFX counters track posted/polled/evented mailboxes.
