# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-twinhan-dtv-cab-ci.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-twinhan-dtv-cab-ci.c`
Purpose: legacy keymap for the Twinhan DTV CAB CI remote, under `RC_MAP_TWINHAN_DTV_CAB_CI`. It is feature-rich: favorites/text/info/EPG, digits, navigation/editing keys, transport controls, capture/SAP/PIP/zoom, colored keys, and several generic `KEY_F20`..`KEY_F22`. Integration is legacy lookup only. Risk: use of function keys for vendor-specific actions means userspace often needs custom bindings to expose the intended features.
