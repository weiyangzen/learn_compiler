# Research: sources/bpf-next/drivers/media/radio/radio-aztech.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-aztech.c`
- Purpose: ISA radio driver for Aztech cards, again layered over `radio-isa`.
- Important symbols/deps: `struct aztech`, board register bit definitions, LM7000 pin emitter `aztech_set_pins()`, stereo detect `aztech_g_rxsubchans()`, tune detect `aztech_g_signal()`, and 2-bit volume/mute mapping in `aztech_s_mute_volume()`.
- Integration/risk/study notes: minimal board logic; the framework supplies probing, controls, and node registration. Risk is low-resolution volume control (`max_volume = 3`) and hard dependence on two supported I/O ports.
