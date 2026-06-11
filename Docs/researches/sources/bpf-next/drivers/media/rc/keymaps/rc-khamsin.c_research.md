# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-khamsin.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-khamsin.c`
- Purpose: NECX keymap for the KHAMSIN IR/BT remote’s IR mode.
- Important symbols: `khamsin[]`, `khamsin_map`, `RC_PROTO_NECX`, `RC_MAP_KHAMSIN`.
- Dependencies/integration: RC-core only models IR-visible controls; comments explain the remote also has BT/STB mode.
- Risks/study notes: scope is intentionally partial because the remote is dual-mode; useful when studying how Linux splits IR and BT handling paths.
