# Research: sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_ptp.c

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_ptp.c`
- Purpose: PTP clock implementation for Hellcreek, including clock read/set/adjust operations, overflow tracking, LED exposure, and clock registration.
- Important symbols/config:
  `hellcreek_ptp_read/write()`, `hellcreek_ptp_gettime_seconds()`, `hellcreek_ptp_gettimex()`, `hellcreek_ptp_settime()`, `hellcreek_ptp_adjfine()`, `hellcreek_ptp_adjtime()`, `hellcreek_ptp_setup()/free()`.
  `hellcreek_led_setup()` maps two internal status bits to LED class devices.
- Dependencies: PTP clock kernel APIs, delayed work, OF LED child parsing, local timestamp worker hook (`do_aux_work = hellcreek_hwtstamp_work`), and the private state in `struct hellcreek`.
- Integration role: provides the shared time base that both taprio scheduling and packet timestamp reconstruction rely on, and exposes the clock plus LEDs to the system.
- Risks:
  hardware seconds are only partially available, so software tracks overflow via `seconds` and `last_ts`; correctness depends on periodic overflow work and frequent enough reads.
  `hellcreek_led_setup()` assumes exactly two available LED child nodes and treats absence as an error.
  PTP drift/offset programming is hardware-specific and packed into repeated halfword writes; any sequencing bug would be subtle.
- Study notes: `__hellcreek_ptp_gettime()` is the core mental model. It converts a nanoseconds-only-ish hardware counter into a monotonically extended software clock.
