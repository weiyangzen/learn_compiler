# Research: sources/bpf-next/sound/soc/codecs/rt700-sdw.c

Source group: `group-004316-1377d2844fa0`
Grouped report: `Docs/researches/groups/group-004316-1377d2844fa0_research.md`

## `sources/bpf-next/sound/soc/codecs/rt700-sdw.c`
- Purpose: SoundWire transport/glue layer for RT700, providing regmap translation, slave property callbacks, bus clock configuration handoff, interrupt scheduling, PM integration, and driver probe/remove.
- Important symbols/config: `rt700_sdw_read()`/`rt700_sdw_write()`, `rt700_regmap`, `rt700_sdw_regmap`, `rt700_slave_ops`, `rt700_update_status()`, `rt700_read_prop()`, `rt700_bus_config()`, and the PM callbacks that cache/sync selected regmap regions.
- Dependencies: SoundWire core (`sdw_slave`, properties, stream lifecycle, interrupt/status callbacks), regmap, runtime/system PM, and codec-side helpers from [`rt700.c`](sources/bpf-next/sound/soc/codecs/rt700.c) plus defaults from [`rt700-sdw.h`](sources/bpf-next/sound/soc/codecs/rt700-sdw.h).
- Integration role: this file makes the SDW slave look like a normal register-backed codec by translating RT700’s HDA-style and private-index address spaces into SoundWire transactions, then hands control to `rt700_init()`/`rt700_io_init()`.
- Risks: the custom read path is subtle and unusual. In translated/indexed cases it performs preparatory writes before collecting `RT700_READ_HDA_*`, and some branches use the incoming `*val` during a read path, which is non-obvious and worth validating against regmap expectations. Resume only syncs two register regions, so cache coverage must stay aligned with actual writable ranges.
- Study notes: separate the file into two concepts: address translation/regmap emulation, then SoundWire lifecycle callbacks. The property bitmaps show the exposed data ports: sources on ports 2 and 4, sinks on 1 and 3.
