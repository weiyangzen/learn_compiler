# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_fw.c

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_fw.c`
Purpose: firmware communication layer for Broadcom RoCE, centered on CMDQ submission, CREQ completion processing, IRQ/tasklet handling, MMIO mailbox/doorbell mapping, and firmware initialize/deinitialize commands.

Important symbols/configuration: `bng_re_alloc_fw_channel`/`bng_re_free_rcfw_channel`; CREQ service path `bng_re_service_creq`; command path `__send_message_basic_sanity`, `__send_message`, `__wait_for_resp`, `bng_re_rcfw_send_message`; MMIO setup `bng_re_map_cmdq_mbox`, `bng_re_map_creq_db`; IRQ control `bng_re_rcfw_start_irq`, `bng_re_rcfw_stop_irq`; channel enable/disable `bng_re_enable_fw_channel`, `bng_re_disable_rcfw_channel`; firmware state commands `bng_re_init_rcfw`, `bng_re_deinit_rcfw`; timeout fallback mapper `bng_re_map_rc`.

Dependencies: PCI BAR mapping, Linux IRQ/tasklet APIs, Broadcom RoCE HSI command/event structures, hardware queue utilities from `bng_res.h`, and response helper macros from TLV/HSI headers.

Integration role: this is the slow-path transport between driver and device firmware. `bng_dev.c` uses it for initial bootstrap, while later provider operations likely use `bng_re_rcfw_send_message()` to create/modify/destroy RDMA objects.

Risks: command completion depends on cookie-indexed shared state and tasklet-based CREQ draining, so lock discipline is critical; timeout handling marks waiter dead and may map some destroy-like failures to success, which is convenient but can hide partial cleanup; `__wait_for_resp()` loops forever around timed waits until the entry clears, so true permanent stalls rely on underlying wake/error behavior; BAR/IRQ disable paths must match enable paths exactly.

Study notes: follow the state machine in order: allocate queues, map mailbox/doorbell, start IRQ/tasklet, `bng_re_start_rcfw()`, `INITIALIZE_FW`; then inspect how cookies and `crsqe_tbl` bridge synchronous callers to asynchronous CREQ completions.
