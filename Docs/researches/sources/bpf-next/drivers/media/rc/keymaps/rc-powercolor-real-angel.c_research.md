# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-powercolor-real-angel.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-powercolor-real-angel.c`
Purpose: legacy keymap for the Powercolor Real Angel 330 remote, exported as `RC_MAP_POWERCOLOR_REAL_ANGEL`. It covers TV-style controls plus app/media-specific functions like `KEY_MEDIA`, `KEY_SWITCHVIDEOMODE`, snapshot, autoscan, FM radio, and full-screen. Dependencies are minimal. Risk: several functions are application-centric, so on generic userspace stacks some keys may feel arbitrary without product-specific bindings.
