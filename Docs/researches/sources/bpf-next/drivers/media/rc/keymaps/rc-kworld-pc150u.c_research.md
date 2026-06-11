# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-pc150u.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-pc150u.c`
- Purpose: keymap for Kworld PC150-U remotes.
- Important symbols: `kworld_pc150u[]`, `kworld_pc150u_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_KWORLD_PC150U`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: includes desktop-oriented keys like `KEY_EMAIL`, `KEY_SYSRQ`, `KEY_SOUND`, and color keys repurposed as A/B/C, so user-facing behavior may be application-specific.
