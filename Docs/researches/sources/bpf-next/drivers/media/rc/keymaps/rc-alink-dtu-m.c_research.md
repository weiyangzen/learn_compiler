# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-alink-dtu-m.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-alink-dtu-m.c`
- Purpose: keymap module for the A-Link DTU(m) slim remote.
- Important symbols: `alink_dtu_m[]`, `alink_dtu_m_map`, `RC_PROTO_NEC`, `RC_MAP_ALINK_DTU_M`.
- Dependencies/integration: standard RC-core map registration; intended for NEC-decoded scancodes.
- Risks/study notes: compact table with no special handling; only visible nuance is vendor-specific semantic labeling such as `KEY_NEW` for a PIP-marked button.
