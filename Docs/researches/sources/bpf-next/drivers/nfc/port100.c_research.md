# Research: sources/bpf-next/drivers/nfc/port100.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/port100.c`
Purpose: USB driver for Sony Port-100 NFC readers, bridging the Linux `nfc_digital` stack to the device’s proprietary framed command protocol.

Important symbols/configuration: protocol/capability masks (`PORT100_PROTOCOLS`, `PORT100_CAPABILITIES`), frame layout helpers (`port100_frame`, checksum macros, ACK frame), RF/framing tables (`in_rf_settings`, `tg_rf_settings`, `in_protocols`, `tg_protocols`), and the driver state structs `port100` and `port100_cmd`.

Dependencies/integration: depends on USB bulk URBs and `net/nfc/digital.h`; probe negotiates command type, reads firmware version, allocates/registers `nfc_digital_dev`, and exposes initiator/target ops through `port100_digital_ops`.

Risks/study notes: command state is effectively single-flight via `dev->cmd`; cancellation is subtle (`cmd_cancel`, `out_urb_lock`, ACK-as-cancel). Array indexing is guarded but protocol correctness relies on exact framing/checksum rules and careful SKB head/tailroom management. Response parsing assumes minimum payload sizes in several paths.
