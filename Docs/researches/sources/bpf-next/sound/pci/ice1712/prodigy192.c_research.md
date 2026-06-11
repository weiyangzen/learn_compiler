# Research: sources/bpf-next/sound/pci/ice1712/prodigy192.c

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/prodigy192.c`
- Board support for Audiotrak Prodigy 192 and optional MI/ODI/O S/PDIF add-on. It programs a STAC9460 codec via I2C, optionally discovers and drives an AK4114 receiver over a 4-wire GPIO protocol, exposes DAC/ADC and input-source controls, and updates codec clocking on sample-rate changes.
- Important symbols are `struct prodigy192_spec`, `stac9460_*` helpers and kcontrols, `stac9460_set_rate_val()` for safe rate-change muting, the 4-wire AK4114 transport (`write_data`, `read_data`, `prodigy192_4wire_start/finish`), and `prodigy192_miodio_exists()` which probes the add-on by register write/readback.
- Integration is through `prodigy192_init()` installing `ice->gpio.set_pro_rate`, optional `spec->ak4114`, and `prodigy192_add_controls()` which conditionally calls `snd_ak4114_build()` against the generic SPDIF capture PCM. EEPROM defaults also set GPIO directions/masks for the add-on wiring.
- Risks/study notes: STAC9460 ADC put handlers overwrite `change` per channel instead of aggregating it, so their return value reflects only the last lane touched; the add-on probe temporarily mutates an AK4114 register; and most codec state is read directly from hardware rather than maintained in a coherent shadow structure. The split between always-present STAC9460 logic and optional AK4114 logic is the main design boundary.
