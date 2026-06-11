# Research: sources/bpf-next/drivers/usb/storage/karma.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/karma.c`
- Purpose: small quirk transport for the Rio Karma player, which must be switched into and out of storage mode with a vendor bulk handshake.
- Important symbols/config: `rio_karma_send_command()` emits a 40-byte `"RIOP\0"` command with a rolling static sequence number and waits for a 512-byte ack; `karma_data` tracks `in_storage` and a receive buffer; command constants are `RIO_ENTER_STORAGE`, `RIO_LEAVE_STORAGE`, and `RIO_RESET`.
- Dependencies/integration: `rio_karma_init()` allocates driver state and enters storage mode during device init; `rio_karma_transport()` wraps normal `usb_stor_Bulk_transport()` and only intercepts `READ_10` and `START_STOP`.
- Risks/study notes: protocol state is minimal and assumes `READ_10` is the first access needing storage mode; static `seq` is shared at file scope rather than per device; failures return transport-level failure without richer recovery logic.
