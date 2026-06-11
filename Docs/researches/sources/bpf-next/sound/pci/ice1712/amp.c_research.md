# Research: sources/bpf-next/sound/pci/ice1712/amp.c

Source group: `group-004247-63c5f41f54ad`
Grouped report: `Docs/researches/groups/group-004247-63c5f41f54ad_research.md`

## `sources/bpf-next/sound/pci/ice1712/amp.c`
- VT1724 board-support file for AMP AUDIO2000 and Chaintech AV-710 variants; it is narrowly focused on codec bring-up and a small AC97 tweak, not a full mixer implementation.
- `wm_put()` writes WM8728 registers over VT1724 I2C, and `snd_vt1724_amp_init()` sets `num_total_dacs/adcs` plus a small WM register init table for the AV-710 path. `snd_vt1724_amp_add_controls()` flips VT1616 AC97 register `0x5a` to route read outputs.
- Integration is via `snd_vt1724_amp_cards[]`, where each subvendor entry supplies `.chip_init` and `.build_controls` hooks to the common VT1724 core.
- Key risks/study notes: comments admit only “basic functionality” is used; AV-710 has an extra WM8728 on `PSDOUT4` but no visible user controls; behavior depends on `ice->eeprom.subvendor`, which is also complicated by the ID collision described in `amp.h`.
