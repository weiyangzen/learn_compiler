# Research: sources/bpf-next/drivers/nvmem/lan9662-otpc.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/lan9662-otpc.c`
Purpose: byte-addressable OTP controller driver for Microchip LAN9662, supporting read and one-way write semantics.

Important symbols: power/control helpers (`lan9662_otp_power`, `lan9662_otp_execute`, `lan9662_otp_set_address`), per-byte `lan9662_otp_read_byte()`/`write_byte()`, and top-level `lan9662_otp_read()`/`write()`. Writes OR new data with existing fuse state, matching OTP behavior.

Dependencies/integration: MMIO platform driver exposing `lan9662-otp` as a writable NVMEM device.

Risks/study notes: loops power the OTP block for each high-level access. Errors distinguish prohibited reads/writes from generic controller failure. Byte-wise programming can be slow, but simplifies partial updates.
