# Research: sources/bpf-next/sound/pci/ice1712/se.c

Source group: `group-004250-37ea6782437d`
Grouped report: `Docs/researches/groups/group-004250-37ea6782437d_research.md`

## `sources/bpf-next/sound/pci/ice1712/se.c`
- Low-level support for ONKYO SE-200PCI and SE-90PCI. SE-200PCI programs three external codecs with mixed control buses: WM8740 is wire-configured, WM8766 uses manual 3-wire GPIO shifting, and WM8776 uses VT1724 I2C; user-visible mixer state is stored in `struct se_spec` and exposed through `se200pci_cont[]`.
- Integration enters via `se_init()`/`se_add_controls()` and `snd_vt1724_se_cards[]`, with EEPROM images embedded in the file. Risks/study notes: this file reimplements codec control logic instead of using the generic `wm8766`/`wm8776` helpers; SE-200PCI mixer state is a software cache initialized mostly from zero rather than register reads; WM8776 reset is documented as unreliable and worked around by replaying a full default register table.
