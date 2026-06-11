# Research: sources/bpf-next/sound/pci/ice1712/juli.h

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/juli.h`
- Tiny board descriptor header for Juli@ support.
- Important definitions are `JULI_DEVICE_DESC`, the subvendor ID `VT1724_SUBDEVICE_JULI`, and the exported card table `snd_vt1724_juli_cards[]`.
- Integration role is purely declarative: it gives the board-specific source a stable ID and lets the generic driver include its card table in `card_tables[]`.
