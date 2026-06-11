# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_intr.c

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_intr.c`
Implements blocking wait helpers for device-wide and per-context interrupts using wait queues and the driver’s `int_cond/int_type/int_err` fields. The key entrypoints are `s5p_mfc_wait_for_done_dev()`, `s5p_mfc_wait_for_done_ctx()`, and the corresponding `*_clean_*_int_flags()` reset helpers; both waits treat either the target command or `S5P_MFC_R2H_CMD_ERR_RET` as wake conditions. Integration role is synchronization between command submission and IRQ completion across open/init/frame operations. Risks: timeout/error paths return `1` rather than standard negative errno values, so callers must interpret this convention correctly; the helpers also assume the surrounding IRQ path sets and wakes the wait queues reliably.
