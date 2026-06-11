# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-mk12.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-mk12.c`
Purpose: NECX keymap for the Pixelview MK-F12 / Ultra Pro remote, exposed as `RC_MAP_PIXELVIEW_MK12`. Important entries include TV/radio/source/timeshift-style controls and standard transport/navigation. Integration is the same static map pattern. Risk: symbolic choices like `KEY_DIGITS` for “+100” and `KEY_AGAIN` for “loop” are compatibility-minded rather than universally intuitive.
