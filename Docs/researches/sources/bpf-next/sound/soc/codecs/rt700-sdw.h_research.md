# Research: sources/bpf-next/sound/soc/codecs/rt700-sdw.h

Source group: `group-004316-1377d2844fa0`
Grouped report: `Docs/researches/groups/group-004316-1377d2844fa0_research.md`

## `sources/bpf-next/sound/soc/codecs/rt700-sdw.h`
- Purpose: regcache seed data for the RT700 SoundWire-facing regmap.
- Important symbols/config: `rt700_reg_defaults[]`, spanning low register pages, HDA verb windows, vendor/private regions, and several extended addresses such as `0x75201a` and `0x75206b`.
- Dependencies: consumed by `rt700_regmap` in [`rt700-sdw.c`](sources/bpf-next/sound/soc/codecs/rt700-sdw.c); format relies on `struct reg_default`.
- Integration role: allows the main regmap to use `REGCACHE_MAPLE` with known startup values before the device is fully initialized or after resume.
- Risks: the table is entirely magic-number driven. There is a visible duplicate entry for `0x7303`, which may be harmless but suggests hand-maintained data that deserves diff-based auditing.
- Study notes: compare this table with `rt700_io_init()` writes to see which defaults are immediately overridden versus relied on as cached baseline state.
