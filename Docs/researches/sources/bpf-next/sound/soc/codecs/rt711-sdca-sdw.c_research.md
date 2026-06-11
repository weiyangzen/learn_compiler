# Research: sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.c

Source group: `group-004316-1377d2844fa0`
Grouped report: `Docs/researches/groups/group-004316-1377d2844fa0_research.md`

## `sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.c`
- Purpose: SoundWire SDCA transport/PM/interrupt layer for RT711 SDCA, with separate byte and multibyte regmaps, slave property setup, attach-time initialization trigger, and SDCA interrupt handling.
- Important symbols/config: readable/volatile predicates for normal and MBQ regmaps, `rt711_sdca_regmap`, `rt711_sdca_mbq_regmap`, `rt711_sdca_update_status()`, `rt711_sdca_read_prop()`, `rt711_sdca_interrupt_callback()`, and the PM callbacks that mask SDCA interrupts and resync caches.
- Dependencies: SoundWire SDCA helpers/macros, runtime/system PM, regmap, and unseen codec-side definitions from `rt711-sdca.h` plus defaults from [`rt711-sdca-sdw.h`](sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.h).
- Integration role: owns SDW/SDCA enumeration and interrupt semantics for RT711. It re-enables interrupt masks after reattach when a jack is active, schedules deferred jack detection on SDCA cascade interrupts, and hands actual codec init to `rt711_sdca_init()` / `rt711_sdca_io_init()`.
- Risks: interrupt handling is complex and lock-heavy by design: it cancels pending work, reads/clears multiple SDCA status registers, retries up to three times, and conditionally merges cached status. That is robust but difficult to reason about under suspend/resume races. Correctness also depends on external jack-work code not shown here.
- Study notes: unlike RT700, this driver uses two regmaps because SDCA controls mix byte and 16-bit MBQ accesses. The slave properties show one sink port and two source ports, plus active DP0 channel-prepare behavior.
