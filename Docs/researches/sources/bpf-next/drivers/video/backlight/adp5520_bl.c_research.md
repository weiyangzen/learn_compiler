# Research: sources/bpf-next/drivers/video/backlight/adp5520_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/adp5520_bl.c`
- Platform backlight driver for ADP5520/ADP5501 PMICs with optional ambient-light auto-adjust and a sysfs tuning surface for ALS levels.
- Important pieces: `adp5520_bl_set()` switches between manual brightness and auto-adjust by manipulating `ADP5520_BL_AUTO_ADJ` and `ADP5520_DAYLIGHT_MAX`; `adp5520_bl_setup()` programs brightness/dim trip points and fade behavior; custom sysfs attributes expose dark/office/daylight max/dim registers.
- Integration/risk/study notes: depends on parent MFD helpers like `adp5520_write/read/set_bits/clr_bits`; register writes often OR error codes together, which is compact but can obscure first-failure provenance, and sysfs writes accept raw integer values with little validation beyond `kstrtoul()`.
