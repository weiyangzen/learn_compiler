# Research: sources/bpf-next/drivers/nfc/pn533/uart.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn533/uart.c`
- Purpose: serdev UART transport for PN532 devices, with wakeup sequencing and stream reassembly.
- Important symbols: `struct pn532_uart_phy`, `enum send_wakeup`, `pn532_uart_send_frame()`, `pn532_uart_abort_cmd()`, timeout handler `pn532_cmd_timeout()`, frame detector `pn532_uart_rx_is_frame()`, and serdev receive callback `pn532_receive_buf()`.
- Dependencies: serdev, timer API, the shared PN533 core, and the PN532 autopoll device type.
- Integration role: writes wakeup bytes before commands when needed, scans the byte stream for complete PN532 frames, retries the current output buffer on timeout, and registers the NFC device through `pn53x_register_nfc()`.
- Risks: timeout resend uses `cur_out_buf` directly, so correctness depends on the command buffer still being valid. The stream parser only detects plausible frame boundaries, leaving full validity to the core; noisy lines can therefore cause repeated resync/false starts. Overflow just trims `recv_skb`, silently discarding accumulated bytes.
- Study notes: probe opens the serial port to run setup at 115200 baud, then closes it again; later `dev_up`/`dev_down` handle runtime open/close and wakeup policy.
