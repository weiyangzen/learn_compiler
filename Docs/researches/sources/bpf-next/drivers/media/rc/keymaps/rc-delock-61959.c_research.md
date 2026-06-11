# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-delock-61959.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-delock-61959.c`
- Purpose: NECX keymap for Delock 61959 remotes.
- Important symbols: `delock_61959[]`, `delock_61959_map`, `RC_PROTO_NECX`, `RC_MAP_DELOCK_61959`.
- Dependencies/integration: standard RC-core map registration.
- Risks/study notes: small, focused map with both `KEY_POWER` and `KEY_POWER2`; userspace needs to distinguish soft power versus alternate power semantics if it cares.
