# Research: sources/bpf-next/drivers/media/radio/Kconfig

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/Kconfig`
- Purpose: build-time menu for radio adapters, spanning USB, PCI, I2C, ISA, and helper/framework options.
- Important config: top-level `RADIO_ADAPTERS`, nested ISA menu `V4L_RADIO_ISA_DRIVERS`, umbrella/helper symbols like `RADIO_TEA575X` and `RADIO_ISA`, and per-driver options including fixed I/O port choices, probe toggles, and mute-frequency parameters.
- Integration/risk/study notes: many legacy drivers are hard-wired to board-specific ports or subsystem dependencies; Kconfig is part of their runtime behavior because default ports, probe enablement, and helper selection are baked into compile-time choices.
