# Research: sources/bpf-next/drivers/usb/serial/ipw.c

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/ipw.c`
- Purpose: USB serial driver for an IPWireless 3G UMTS TDD modem, layered on `usb-wwan` helpers for bulk data while adding modem-specific vendor control sequences.
- Important symbols/configuration:
  - One supported VID/PID pair: `IPW_VID`/`IPW_PID`.
  - Vendor control request constants: `IPW_SIO_INIT`, `IPW_SIO_RXCTL`, `IPW_SIO_HANDFLOW`, `IPW_SIO_SET_PIN`, `IPW_SIO_PURGE`.
  - Line/pin constants: baud enum values, `IPW_PIN_SET/CLR*`, fake modem-status interpretations.
  - `ipw_open()` sequence: init, clear halts, `usb_wwan_open()`, enable RX bulk, send 16-byte flow-control blob.
  - `ipw_attach()` allocates `usb_wwan_intf_private`; `ipw_dtr_rts()` toggles modem pins with vendor controls; `ipw_close()` purges and disables RX before `usb_wwan_close()`.
- Dependencies:
  - Strong dependency on `usb-wwan.h` and its port probe/remove/write/open/close helpers.
  - USB control messages carry most device-specific semantics.
- Integration role:
  - Provides modem-specific session bring-up/teardown and signal control, while delegating data-path behavior to shared WWAN serial code.
- Risks:
  - Comments say DCD/DTR/RTS/CTS handling is partly faked and not fully understood.
  - `IPW_SIO_SET_LINE` and `IPW_SIO_SET_PIN` share request value `0x03`, indicating protocol ambiguity or multifunction interpretation.
  - Flow-control buffer is opaque and sniff-derived rather than self-explanatory.
- Study notes:
  - Read this as a thin protocol adaptation layer over `usb_wwan`.
  - The open order matters: open read path before enabling modem RX bulk.
