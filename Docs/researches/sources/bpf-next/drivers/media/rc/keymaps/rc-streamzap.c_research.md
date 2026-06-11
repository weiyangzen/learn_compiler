# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-streamzap.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-streamzap.c`
Purpose: keymap for the Streamzap PC Remote using `RC_PROTO_RC5_SZ`, a Streamzap-specific RC5 variant with an extra bit. Important symbols are the dense `streamzap[]` transport/navigation/color-key table and `RC_MAP_STREAMZAP`. Integration role is to pair with receivers that already decode the slightly nonstandard protocol. Risk/study note: the comment about “almost, but not quite, RC-5” is the main protocol caveat; the keymap itself is otherwise conventional.
