# Research: sources/bpf-next/drivers/mailbox/mtk-cmdq-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mtk-cmdq-mailbox.c`
- Purpose: MediaTek CMDQ/GCE mailbox controller that schedules DMA-backed command packets onto hardware threads, using the mailbox framework as a submission/completion transport.
- Important symbols/config: `cmdq_thread` models one GCE thread and its busy task list; `cmdq_task` wraps a submitted `cmdq_pkt`; `gce_plat` captures per-SoC thread count, address shift, optional MMInfra offset, VM support, and clock topology; controller uses ACK-driven completion (`txdone_irq=false`, `txdone_poll=false`).
- Core flow: `cmdq_mbox_send_data()` creates a `cmdq_task`, resets or suspends the hardware thread, programs current/end PC, optionally patches the prior task’s final instruction to `CMDQ_JUMP_BY_PA`, resumes execution, and appends the task to `task_busy_list`; IRQ handler walks finished/error tasks, emits `mbox_chan_received_data()` with `cmdq_cb_data`, and disables idle threads.
- Dependencies/integration: tightly coupled to `linux/mailbox/mtk-cmdq-mailbox.h`, DMA-coherent command buffers, runtime PM, multiple clocks, and SoC-specific register layout/VM setup; `cmdq_xlate()` uses phandle args `[thread, priority]`.
- Risks/study notes: task lifetime depends on DMA buffer validity and precise PC/end address math; suspend/resume warns if tasks are still active; shutdown/flush paths may complete pending tasks with `-ECONNABORTED`, and error IRQ handling rewinds execution to the current task before resuming.
