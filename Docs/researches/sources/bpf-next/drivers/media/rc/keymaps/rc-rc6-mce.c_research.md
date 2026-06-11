# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-rc6-mce.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-rc6-mce.c`
Purpose: canonical RC6-MCE keymap for Windows Media Center/eHome remotes, exported as `RC_MAP_RC6_MCE` with `RC_PROTO_RC6_MCE`. This is a central integration asset: many receivers default to this map, and it includes broad media-center coverage, colored keys, application launch buttons, and TV-specific extras. Dependencies are only rc-core keymap interfaces, but the map is semantically important across multiple drivers. Risk/study note: some keys reflect OEM variants and historic repurposing (`KEY_SLEEP` formerly PC power, duplicate `KEY_PLAYPAUSE` entries), so downstream behavior must tolerate remote-family variation.
