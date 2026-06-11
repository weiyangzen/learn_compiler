# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-total-media-in-hand.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-total-media-in-hand.c`
Purpose: NECX keymap for the original Total Media In Hand remote, exported as `RC_MAP_TOTAL_MEDIA_IN_HAND`. It uses the same `0x02bd` extended address family as TerraTec slim, but button semantics differ. Integration role is map lookup after NECX decode. Risk: shared address family with other remotes means correct `map_name` selection is essential; raw decode alone cannot pick the intended UX mapping.
