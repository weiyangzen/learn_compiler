# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-winfast.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-winfast.c`
Purpose: broad legacy keymap for Leadtek Winfast remotes used by both `bttv` and `cx88`, under `RC_MAP_WINFAST`. Important details are its extensive coverage of tuner/audio/video/source, navigation, teletext, sleep, color keys, fine-tune, PIP, timeshift, menu/cancel/channel surf/subtitle/language, DVD/radio, and extra MCE-mode keys for newer variants. Integration role is shared compatibility across multiple capture drivers. Risk: comments show model-specific differences and inverted label meanings, so this map intentionally optimizes for cross-device support rather than one exact handset.
