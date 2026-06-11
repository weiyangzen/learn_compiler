# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_rtt.h

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_rtt.h`
- Purpose: public header for RTT support, gated by `CONFIG_ATH9K_PCOEM`.
- Important symbols: exposes the RTT control/save/restore API when enabled; otherwise replaces each function with inline no-op/false stubs.
- Dependencies: depends on ath9k core types and on build-time `CONFIG_ATH9K_PCOEM`.
- Integration role: isolates optional RTT functionality from the rest of the driver so call sites do not need their own `#ifdef` blocks.
- Risks: behavior changes completely with config; callers must tolerate `false`/no-op returns when RTT is compiled out.
- Study notes: this is a thin feature gate; the real logic is entirely in `ar9003_rtt.c`.
