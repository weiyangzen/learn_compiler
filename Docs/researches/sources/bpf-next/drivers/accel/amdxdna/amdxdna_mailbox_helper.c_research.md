# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox_helper.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox_helper.c`
- Purpose: synchronous request helper wrapping mailbox send plus completion wait.
- Key symbols/config: `xdna_msg_cb()` copies response payload from MMIO and completes; `xdna_send_msg_wait()` sends then waits with fixed `RX_TIMEOUT`.
- Dependencies/integration: expected to be used by firmware RPC/message functions not shown here.
- Risks/study notes: callback treats size mismatch as `-EINVAL` and still completes; timeout handling reports `-ETIME` but does not cancel the in-flight mailbox slot.
