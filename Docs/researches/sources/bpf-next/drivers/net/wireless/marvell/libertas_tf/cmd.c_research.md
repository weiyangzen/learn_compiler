# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/cmd.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/cmd.c`
- Purpose: command engine and selected firmware-control helpers for the thinfirm driver.
- Key symbols: region/channel tables, `lbtf_cmd_copyback()`, `lbtf_update_hw_spec()`, `lbtf_set_channel()`, `lbtf_beacon_set()`, `lbtf_beacon_ctrl()`, command-queue helpers (`lbtf_queue_cmd()`, `lbtf_submit_command()`, `lbtf_execute_next_command()`), `__lbtf_cmd_async()`, `__lbtf_cmd()`, and `lbtf_process_rx_command()`.
- Dependencies/integration: depends on `libertas_tf.h` types and ops, especially `priv->ops->hw_host_to_card`; integrates with the thinfirm worker/timer model via command queues, `command_timer`, and `cmd_work`.
- Risks/study notes: response processing validates both sequence number and `CMD_RET(curcmd)` and treats firmware result `0x0004` as retry-by-timeout; region code is explicitly clamped to 8 bits due buggy firmware; partial allocation failure in `lbtf_allocate_cmd_buffer()` is not cleaned up in the visible function.
