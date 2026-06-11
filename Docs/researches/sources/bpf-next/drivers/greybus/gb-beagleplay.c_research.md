# Research: sources/bpf-next/drivers/greybus/gb-beagleplay.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/gb-beagleplay.c`
- Purpose: BeaglePlay Greybus transport over `serdev` using HDLC framing over UART, plus CC1352 firmware flashing support through a serial bootloader.
- Important symbols/config: HDLC constants (`HDLC_FRAME`, `HDLC_ESC`, `HDLC_XOR`), address constants (`ADDRESS_GREYBUS`, `ADDRESS_DBG`, `ADDRESS_CONTROL`), `TX_CIRC_BUF_SIZE`, `GB_MAX_CPORTS`, `struct gb_beagleplay`, bootloader command/status enums, `gb_hdlc_driver`, `cc1352_bootloader_ops`.
- Dependencies: `serdev`, GPIO descriptors, firmware upload API, CRC32/CRC-CCITT helpers, circular buffer macros, `gb_hd_create()/add()/del()/put()`, `greybus_data_rcvd()`, `greybus_message_sent()`.
- Integration role: another concrete Greybus host backend, but UART-based and tightly coupled to BeaglePlay board management and CC1352 firmware lifecycle.
- Risks: `gb_message_cancel()` is empty, so transport-level cancellation is not implemented; `gb_message_send()` reports completion via `greybus_message_sent(..., 0)` immediately after queueing into the HDLC TX buffer, not after physical transmission; bootloader completion objects are initialized in `gb_fw_init()` but not visibly reinitialized before each wait, which can make repeated command waits unreliable; `cc1352_bootloader_rx()` contains a duplicated oversized-buffer check.
- Study notes: HDLC TX avoids partial-frame writes by calculating worst-case escaped length, waiting for space outside the spinlock, then atomically enqueuing the full frame; flashing mode tears down Greybus/SVC first, toggles GPIOs into bootloader mode, and rebuilds Greybus after reset/CRC verification.
