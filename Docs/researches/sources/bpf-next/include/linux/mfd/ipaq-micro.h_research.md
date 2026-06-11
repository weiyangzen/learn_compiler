# Research: sources/bpf-next/include/linux/mfd/ipaq-micro.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/ipaq-micro.h`
Purpose: message framing/state definitions for the Compaq iPAQ microcontroller MFD. Important symbols: TX/RX buffer sizes and SOF byte, message IDs for keyboard/touchscreen/EEPROM/thermal/battery/etc., RX parser `enum rx_state`, TX/RX state structs, `struct ipaq_micro_msg`, `struct ipaq_micro` parent state with callbacks and queue, and synchronous/asynchronous send wrappers around `ipaq_micro_tx_msg()`. Dependencies/integration: uses spinlocks, completions, and lists; client drivers attach async key/touchscreen callbacks or send request/response messages through the parent. Risks/study notes: sync wrapper waits unconditionally after transmit, so completion signaling must be robust or callers can deadlock. The version string is fixed at 5 bytes, implying 4 chars plus terminator or raw packed usage elsewhere.
