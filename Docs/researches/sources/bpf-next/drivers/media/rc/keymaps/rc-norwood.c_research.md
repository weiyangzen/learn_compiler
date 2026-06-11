# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-norwood.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-norwood.c`
Purpose: legacy keymap for Norwood Micro TV tuner remotes, registered as `RC_MAP_NORWOOD` with `RC_PROTO_UNKNOWN`. The table emphasizes multimedia and tuner controls plus some unusual assignments like `KEY_AGAIN`, `KEY_KPPLUS`, and `KEY_ZOOM`. Integration role is purely lookup-driven in rc-core. Risk: `RC_PROTO_UNKNOWN` means decode path depends on legacy/raw handling elsewhere, and comments show some keys are only best-effort semantic matches.
