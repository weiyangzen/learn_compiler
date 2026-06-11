# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-hisi-poplar.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-hisi-poplar.c`
- Purpose: NEC keymap for the HiSilicon Poplar board remote.
- Important symbols: `hisi_poplar_keymap[]`, `hisi_poplar_map`, `RC_PROTO_NEC`, `RC_MAP_HISI_POPLAR`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: `0x0000b2c5` is assigned twice (`KEY_DELETE` and `KEY_BACK`), so later lookup behavior depends on RC-core table handling; this duplication is the main visible correctness risk.
