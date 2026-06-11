# Research: sources/bpf-next/drivers/firmware/thead,th1520-aon.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/thead,th1520-aon.c`
- Purpose: mailbox-based RPC helper library for the T-HEAD TH1520 always-on firmware, with exported init/deinit, generic RPC call, and power-resource update helpers.
- Important symbols: `struct th1520_aon_chan` owns mailbox channel, completion, serialized transaction state, and last ACK buffer; `th1520_aon_call_rpc()` stamps protocol version/service flags, sends the request, waits for ACK, and maps firmware error codes through `th1520_aon_to_linux_errno()`; `th1520_aon_power_update()` builds a packed PM request with big-endian resource/mode fields.
- Dependencies/integration: uses mailbox client APIs, protocol macros/types from `linux/firmware/thead/thead,th1520-aon.h`, and a mailbox channel named `"aon"`; intended as a library for other drivers rather than a standalone platform driver.
- Risks/study notes: only one RPC may be in flight per channel because responses are stored in a single `ack_msg` guarded by `transaction_lock`; ACK validation trusts `hdr->size` only enough to reject mismatched total size before copying; the firmware error-to-errno mapping is policy-heavy and includes non-obvious choices such as `NOTFOUND -> -EEXIST`.
