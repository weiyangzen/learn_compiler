# Research: sources/bpf-next/sound/soc/codecs/rt711-sdca.h

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt711-sdca.h`
Header for the RT711 SDCA path: it defines `struct rt711_sdca_priv`, SDCA entity/control IDs, vendor NIDs/index registers, sample-rate enums, JD source/version enums, and exported init/io-init entry points. It is the shared ABI/config layer for `rt711-sdca.c`, with two register spaces (`regmap` for 8-bit SDCA/control traffic and `mbq_regmap` for 16-bit indexed/vendor registers) and state fields for jack workqueues, calibration locking, interrupt status, mute caches, and GE mode override. Study notes: this file is where magic numbers become meaningful; the visible `rt711_sdca_jack_detect()` declaration has no matching implementation here, so treat it as stale or externally defined until verified elsewhere.
