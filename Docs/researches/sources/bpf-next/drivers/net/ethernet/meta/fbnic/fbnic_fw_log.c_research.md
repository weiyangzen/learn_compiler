# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.c`
- Purpose: manages an in-memory circular firmware log buffer and controls firmware log streaming enable/disable behavior.
- Important symbols/configuration: `fbnic_fw_log_enable()` gates historical-log requests on `MIN_FW_VER_CODE_HIST`; `fbnic_fw_log_init()` allocates a `vmalloc` buffer of `FBNIC_FW_LOG_SIZE`; `fbnic_fw_log_write()` stores variable-length log entries in-place and evicts overlapping older entries from the tail.
- Dependencies: firmware mailbox log request support (`fbnic_fw_xmit_send_logs()`), capability/version state in `fbd->fw_cap`, and data structures from `fbnic_fw_log.h`.
- Integration role: it is the persistence layer behind firmware log consumption, debugfs `fw_log`, and devlink health report mirroring.
- Risks: the ring buffer is hand-managed with raw pointer arithmetic and overlap eviction; correctness depends on alignment and entry placement logic. Log messages arriving before init are rejected with an error. Historical log enabling is intentionally conservative because of older-FW flooding behavior documented in `fbnic_csr.h`.
- Study notes: the list is ordered with newest entries added at the head, and readers like debugfs iterate in reverse to print oldest-to-newest or vice versa depending on traversal choice.
