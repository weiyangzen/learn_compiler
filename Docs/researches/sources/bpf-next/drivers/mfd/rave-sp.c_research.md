# Research: sources/bpf-next/drivers/mfd/rave-sp.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/rave-sp.c`
- Purpose: serdev MFD core for Zodiac RAVE supervisory processor, implementing a framed/escaped UART protocol with per-variant command translation and checksum handling.
- Important symbols/config: framing bytes `STX/ETX/DLE`; `struct rave_sp_deframer` for stream reassembly; `struct rave_sp_reply` keyed by reply code and ACK ID; variant tables select checksum algorithm (`8b2c` or CCITT) and command translation/status retrieval behavior.
- Dependencies: serdev, notifier chains, OF platform population, CRC helpers, and public header `<linux/mfd/rave-sp.h>`.
- Integration role: probe reads `current-speed`, opens/configures the UART, fetches firmware/bootloader status through variant hooks, exposes event notification registration via `devm_rave_sp_register_event_notifier()`, and populates OF child devices.
- Risks: `rave_sp_exec()` ignores the return value of `rave_sp_write()`, so immediate transmit failures only surface as timeout; only one outstanding command is supported via `sp->reply`; malformed framing resets the deframer aggressively, potentially dropping the current and immediately following frame.
- Study notes: event vs reply routing is derived from the top nibble (`RAVE_SP_EVNT_BASE`); ACK code derivation is protocol-specific and not a simple universal offset, hence `rave_sp_reply_code()` and variant `translate()` hooks.
