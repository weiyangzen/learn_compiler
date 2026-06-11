# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00lib.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00lib.h`
- Purpose: shared library header for queue helpers, link tuning, config entry points, firmware/debug/crypto/LED optional hooks, and rate metadata.
- Important symbols: timing constants (`WATCHDOG_INTERVAL`, `LINK_TUNE_INTERVAL`), `struct rt2x00_rate`, `rt2x00_supported_rates`, `RATE_MCS`, many queue/link/firmware/debug/crypto prototypes, and config-dependent inline stubs.
- Dependencies: layered on top of `rt2x00.h`; conditionally compiled features depend on `CONFIG_RT2X00_LIB_*`.
- Integration role: public API for the RT2X00 shared library used by bus/chip drivers and adjacent core modules.
- Risks: compile-time feature guards change behavior materially by replacing subsystems with no-op stubs; callers must tolerate those variants.
- Study notes: if tracing a feature, this header tells whether it is mandatory or gated behind Kconfig.
