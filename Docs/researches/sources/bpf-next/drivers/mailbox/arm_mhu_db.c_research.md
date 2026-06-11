# Research: sources/bpf-next/drivers/mailbox/arm_mhu_db.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/mailbox/arm_mhu_db.c`
- Purpose: doorbell-oriented ARM MHU variant that subdivides physical channels into logical doorbells selected through OF translation.
- Key symbols: `struct mhu_db_channel`, `mhu_db_mbox_xlate()` expecting `(pchan, doorbell)`, `mhu_db_mbox_rx_handler()`, `mhu_db_last_tx_done()`.
- Dependencies/integration: same MHU hardware/register map as `arm_mhu.c`, but exposed through a dynamic mailbox allocation model. `#mbox-cells` must be `2`.
- Risks/study notes: `MHU_CHAN_MAX` is hard-capped at 20 even though the hardware model exposes up to 32 doorbells per physical channel. Shutdown manually frees `con_priv` with `devm_kfree()`. RX handler reports unregistered doorbells as errors instead of masking them away.
