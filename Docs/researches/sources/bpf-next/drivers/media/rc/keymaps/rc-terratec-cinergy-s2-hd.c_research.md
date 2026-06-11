# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-s2-hd.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-s2-hd.c`
Purpose: legacy keymap for the Terratec Cinergy S2 HD remote, registered as `RC_MAP_TERRATEC_CINERGY_S2_HD`. It is close to the PCI variant but with a few semantic differences such as `KEY_IMAGES`, `KEY_MEDIA`, `KEY_VCR`, and `KEY_ESC`. Integration role is again map-only. Risk: multiple Terratec maps with similar layouts mean choosing the correct `map_name` in the driver is important to avoid subtle misbindings.
