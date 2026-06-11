# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-hauppauge.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-hauppauge.c`
- Purpose: very large RC5 keymap covering many Hauppauge remotes across several generations and address spaces.
- Important symbols: `rc5_hauppauge_new[]`, `rc5_hauppauge_new_map`, `RC_PROTO_RC5`, `RC_MAP_HAUPPAUGE`; comments segment the table by remote family (`0x1e`, `0x1f`, `0x1d`, `0x1c`, `0x00`, `0x19`).
- Dependencies/integration: one RC-core map intentionally aggregates gray, old gray, black, MiniStick, HVR-930C, and credit-card remotes.
- Risks/study notes: aggregation is the main maintenance burden, but comments are unusually good; this file is a useful reference for how RC5 address bits are preserved in Linux keymaps.
