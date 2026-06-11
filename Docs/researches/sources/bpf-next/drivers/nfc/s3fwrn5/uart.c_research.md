# Research: sources/bpf-next/drivers/nfc/s3fwrn5/uart.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/uart.c`
Purpose: UART/serdev PHY for S3FWRN82, using the same S3FWRN5 core with a simpler byte-stream receiver.

Important symbols/configuration: `struct s3fwrn82_uart_phy`, `serdev_device_write` transmit path, fixed baudrate `115200`, receive framing based on 3-byte NCI header and payload length byte at offset 2.

Dependencies/integration: plugs into the shared PHY ops and `s3fwrn5_probe/remove`; uses serdev client ops for RX callbacks.

Risks/study notes: RX logic is NCI-only and does not understand firmware-mode framing, so this transport appears suited to S3FWRN82 operational mode rather than firmware download. Partial frame accumulation lives in a single `recv_skb` with fixed size 258.
