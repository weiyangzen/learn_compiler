# Research: sources/bpf-next/drivers/net/can/softing/softing_fw.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/softing/softing_fw.c`
- Firmware/DPRAM control plane for Softing cards: parses “Structured Binary Format” records, loads boot/loader/app images into DPRAM, verifies readback/checksums, issues bootloader/function commands, powers on the card, resets CAN, and converts device timestamps to `ktime_t`.
- Risks/study notes: firmware parsing is manual and alignment/endian conscious; load paths do synchronous polling with timeouts and signal interruption; `softing_startstop()` reinitializes both buses together and currently hard-disables hardware error-frame enablement with `if (0 && error_reporting)`, so berr reporting support is intentionally incomplete.
