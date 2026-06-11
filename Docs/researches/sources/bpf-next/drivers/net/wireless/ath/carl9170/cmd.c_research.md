# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/cmd.c

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/cmd.c`
Purpose: synchronous and asynchronous firmware-command helpers for register access, reset, beacon control, tally collection, and power-save requests. Important symbols: `carl9170_write_reg/read_reg/read_mreg()`, `carl9170_echo_test()`, `carl9170_cmd_buf()`, `carl9170_reboot()`, `carl9170_bcn_ctrl()`, `carl9170_collect_tally()`, and `carl9170_powersave()`. Dependencies/integration: all operations funnel through `carl9170_exec_cmd()` / `__carl9170_exec_cmd()`, translate payloads to little-endian firmware wire format, and update survey/tally state in `struct ar9170`. Risks/study notes: `read_mreg()` intentionally aliases input/output buffers, which is efficient but easy to misuse; tally conversion divides by firmware tick count before accumulating survey times.
