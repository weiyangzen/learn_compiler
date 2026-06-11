# Research: sources/bpf-next/sound/soc/codecs/rt722-sdca-sdw.c

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt722-sdca-sdw.c`
- Purpose: SoundWire transport/bus driver for RT722 SDCA. It defines mixed-byte-width register sizing, regmap setup, slave properties, interrupt handling, and PM flow.
- Important symbols: `rt722_sdca_mbq_size()` classifies every exposed register as 1-byte, 2-byte, or unsupported; `rt722_mbq_config` feeds that into `devm_regmap_init_sdw_mbq_cfg()`; `rt722_sdca_interrupt_callback()` clears SCP/DP0 SDCA interrupt state under `disable_irq_lock`.
- Configuration/data model: `read_prop()` advertises the same logical ports as RT721 (`1/3` sink, `2/6` source), enables lane control support, and uses `clk_stop_timeout = 900`; there is only one logical regmap because width selection is per-register.
- Dependencies: `rt722-sdca.h`, `rt722-sdca-sdw.h`, SoundWire core, regmap, runtime PM.
- Integration role: `rt722_sdca_sdw_probe()` builds the MBQ-aware regmap and calls `rt722_sdca_init()` in the codec file; resume re-enables interrupt masks if system suspend had disabled them.
- Risks: `rt722_sdca_mbq_size()` is effectively the access ABI for every register; adding a new register without updating it will make that register unreadable/unwritable. The interrupt-clear loop retries only three times before warning.
- Study notes: compared with RT721, RT722 collapses standard and vendor accesses into one MBQ-aware regmap instead of two separate regmaps.
