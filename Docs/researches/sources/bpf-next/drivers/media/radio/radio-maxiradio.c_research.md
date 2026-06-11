# Research: sources/bpf-next/drivers/media/radio/radio-maxiradio.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-maxiradio.c`
- Purpose: PCI radio driver for the Guillemot Maxi Radio FM 2000, built around the shared `tea575x` tuner helper.
- Important symbols/deps: `struct maxiradio`, TEA5757 pin mappings, `maxiradio_tea575x_set_pins()/get_pins()`, `snd_tea575x_init()/exit()`, PCI probe/remove, single-instance naming via `atomic_t maxiradio_instance`.
- Integration/risk/study notes: this file is mostly a board-specific transport layer for the generic TEA575x core. Risks: hardware cannot read tuner data back except mono/stereo indication (`cannot_read_data = true`), and comments explicitly note a mute regression when changing frequency.
