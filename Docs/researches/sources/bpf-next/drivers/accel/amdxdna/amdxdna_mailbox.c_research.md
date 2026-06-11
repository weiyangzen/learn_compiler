# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox.c`
- Purpose: generic ring-buffer mailbox transport with MSI-X IRQ reception, message ID tracking, request/response dispatch, and workqueue-based RX handling.
- Key symbols/config: `mailbox_channel`, `xdna_msg_header`, `MAGIC_VAL` message IDs, `TOMBSTONE` ring-wrap marker, `xdna_mailbox_send_msg()`, `xdna_mailbox_start_channel()`, `mailbox_rx_worker()`.
- Dependencies/integration: AIE2 startup creates one mailbox device and management channel; firmware message layer above it supplies opcodes and callbacks.
- Risks/study notes: channel enters permanent `bad_state` on RX parse errors; TX path ignores the `tx_timeout` argument and uses polling loops directly; ring-buffer validation is strict and any firmware corruption disables further IRQ processing.
