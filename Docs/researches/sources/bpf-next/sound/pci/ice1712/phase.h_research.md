# Research: sources/bpf-next/sound/pci/ice1712/phase.h

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/phase.h`
- Header for PHASE-family IDs and PHASE28 GPIO bit definitions.
- Important definitions are `VT1724_SUBDEVICE_PHASE22`, `VT1724_SUBDEVICE_PHASE28`, `VT1724_SUBDEVICE_TS22`, the exported `snd_vt1724_phase_cards[]`, and the `PHASE28_*` GPIO masks used by the SPI/AC97 helper code in `phase.c`.
- Integration role is both identification and hardware pin-map documentation for board-specific low-level code.
