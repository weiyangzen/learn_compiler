# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/mailbox.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/mailbox.c`
- Purpose: low-level mailbox protocol implementation for Wilco EC over MEC/LPC I/O.
- Important symbols: `wilco_ec_prepare()` builds `struct wilco_ec_request` and checksum; `wilco_ec_transfer()` writes header/data, triggers command `0xda`, waits for command/status flags to clear, verifies response checksum/result/size, and copies response bytes; exported `wilco_ec_mailbox()` serializes access with `mailbox_lock`.
- Dependencies/config: raw I/O (`inb/outb`), `cros_ec_lpc_io_bytes_mec()`, mailbox struct definitions from platform data headers.
- Integration role: transport primitive used by all higher-level Wilco functions.
- Risks: timeout is `HZ`, so behavior is scheduler-timing-sensitive; response size is rigidly checked against `EC_MAILBOX_DATA_SIZE`; some commands can opt out of response waiting via `WILCO_EC_FLAG_NO_RESPONSE`.
- Study notes: unlike Chrome EC proper, this driver intentionally does not register as a `cros_ec_device` because protocol semantics differ.
