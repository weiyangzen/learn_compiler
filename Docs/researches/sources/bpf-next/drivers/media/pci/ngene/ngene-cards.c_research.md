# Research: sources/bpf-next/drivers/media/pci/ngene/ngene-cards.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/ngene-cards.c`
- Purpose: card database plus demod/tuner probing/attachment logic for many nGene-based products, including DuoFlex/XO2 variants, EEPROM helpers, and PCI ID matching.
- Important symbols/config: generic I2C helper wrappers, attachment helpers (`demod_attach_*`, `tuner_attach_*`), module detection (`port_has_*`, `port_has_xo2()`), EEPROM tag accessors, `osc_deviation()`, many static frontend/tuner configs, and `ngene_info_*` board descriptors used in `ngene_id_tbl`.
- Dependencies/integration: depends on `ngene.h`, many frontend/tuner headers, `dvb_attach()`/`dvb_module_probe()`, and `ngene_probe()` in `ngene-core.c`, which consumes `driver_data` as `struct ngene_info *`.
- Risks/study notes: probe logic is heuristic and hardware-specific, with fallbacks on alternate I2C addresses and repeated “ping twice” workarounds; several helpers return generic `-ENODEV` on attach failure, so root-cause visibility is limited; EEPROM parsing trusts tag walk structure and is worth reviewing for malformed contents.
