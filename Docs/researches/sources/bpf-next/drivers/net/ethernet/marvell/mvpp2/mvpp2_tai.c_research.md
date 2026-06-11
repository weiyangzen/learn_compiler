# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_tai.c

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_tai.c`
- Purpose: implements PP2.2 TAI/PTP clock support: time read/set, fine frequency adjustment, timestamp reconstruction, and worker-driven coarse time refresh.
- Important symbols: `struct mvpp2_tai`, `mvpp22_tai_adjfine/adjtime/gettimex64/settime64`, `mvpp22_tai_tstamp()`, and `mvpp22_tai_probe()` which registers the Linux PTP clock.
- Dependencies/integration: uses Linux PTP core (`ptp_clock_info`, `ptp_clock_register`, worker scheduling), MMIO register constants from `mvpp2.h`, and `priv->iface_base` as the TAI register window.
- Risks: the file documents a hard hardware hazard around `PTP_EVENT_REQ`; CPU-triggered capture/update operations are indistinguishable from external trigger input, so external pin use can corrupt time operations. Fine adjustment math is range-checked but tightly coupled to the fixed `3ns` period assumption.
- Study notes: timestamps exposed by queues only contain 2 bits of seconds plus 30 bits of nanoseconds, so `mvpp22_tai_tstamp()` relies on the periodically refreshed `tai->stamp`; correctness depends on the aux worker running often enough.
