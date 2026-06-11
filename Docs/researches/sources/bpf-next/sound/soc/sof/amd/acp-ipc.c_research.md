# Research: sources/bpf-next/sound/soc/sof/amd/acp-ipc.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-ipc.c`
- Purpose: AMD ACP mailbox transport and IRQ-thread-side IPC processing.
- Important symbols: `acp_mailbox_{read,write}()`, `acp_sof_ipc_send_msg()`, `acp_sof_ipc_irq_thread()`, `acp_sof_ipc_msg_data()`, `acp_set_stream_data_offset()`.
- Dependencies: scratch-memory memcpy helpers from `acp.c`, SOF IPC core callbacks, ACP semaphore/doorbell registers, compress probe support.
- Integration role: serializes host->DSP message send through hardware semaphore; handles DSP->host request/reply, panic detection, FW-first-boot special case, and probe-compress position interrupts.
- Risks/study notes: reply handling explicitly ignores unmatched replies; `acp_sof_ipc_get_window_offset()` is stubbed to `0`; semaphore acquisition is busy-polled and returns `-EINVAL` on timeout.
