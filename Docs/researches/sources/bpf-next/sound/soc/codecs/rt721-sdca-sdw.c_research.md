# Research: sources/bpf-next/sound/soc/codecs/rt721-sdca-sdw.c

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt721-sdca-sdw.c`
- Purpose: SoundWire bus driver for RT721 SDCA codecs. It creates the normal and MBQ regmaps, declares port/lane capabilities, handles SDCA interrupts, and manages PM/regcache sync.
- Important symbols: readable/volatile helpers for both 8-bit `regmap` and 16-bit `mbq_regmap`; `rt721_sdca_update_status()` re-enables SDCA interrupt masks on reattach and triggers `rt721_sdca_io_init()`; `rt721_sdca_interrupt_callback()` clears cascade/SCP SDCA interrupt state and schedules jack detection work.
- Configuration/data model: `read_prop()` advertises source ports `2` and `6`, sink ports `1` and `3`, full DPNs, lane control support, wake capability, and `clk_stop_timeout = 1380`.
- Dependencies: `rt721-sdca.h`, `rt721-sdca-sdw.h`, `rt-sdw-common.h`, SoundWire core APIs, regmap, runtime PM.
- Integration role: `rt721_sdca_sdw_probe()` builds both regmaps and then calls `rt721_sdca_init()` in the codec file; suspend/resume toggles cache-only mode and syncs both caches on reattach.
- Risks: the readable/volatile address allowlists are large and hand-maintained; interrupt handling merges delayed-work cancellation state into `scp_sdca_stat2` in a narrow way; no explicit bus-config callback means per-stream format/rate programming is deferred entirely to codec `hw_params()`.
- Study notes: unlike RT715 transport, RT721 uses native SDCA register spaces directly and separates standard-byte vs MBQ-word regmaps.
