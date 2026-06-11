# Research: sources/bpf-next/sound/soc/codecs/rt1308-sdw.h

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1308-sdw.h`
- Purpose: SDW-private header defining the RT1308 SDW regcache defaults, SDW address layout helpers, and per-device private state.
- Important symbols/config: `rt1308_reg_defaults[]` seeds cache for standard SDW/device registers plus SDW-windowed codec registers via `RT1308_SDW_OFFSET | (reg << 4)`; `RT1308_SDW_OFFSET_BYTE{0..3}` encode the byte-addressed SDW window; `RT1308_SDW_RESET` wraps the reset register in SDW addressing.
- Dependencies/integration: includes `rt1308.h` macros such as `RT1308_DATA_PATH`, `RT1308_POWER`, `RT1308_POWER_STATUS`, `RT1308_RESET`; `struct rt1308_sdw_priv` is shared across bus config, DAI ops, PM, and DT parsing in the `.c` file.
- Risks: the cache defaults mix raw SDW register addresses and encoded codec-register addresses, so address interpretation must stay consistent with regmap callbacks; `bq_params` is untyped raw bytes, pushing validation burden into the caller code.
- Study notes: the private struct keeps both SoundWire transport state (`sdw_slave`, `params`) and codec state (`rx_mask`, `slots`, `hw_ver`), which explains why DAI callbacks and SDW callbacks share one object.
