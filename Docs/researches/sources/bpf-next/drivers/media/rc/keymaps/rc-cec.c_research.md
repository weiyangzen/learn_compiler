# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-cec.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-cec.c`
- Purpose: built-in CEC remote keymap mapping HDMI CEC user-control codes to Linux input keycodes.
- Important symbols: `cec[]`, exported `cec_map`, `RC_PROTO_CEC`, `RC_MAP_CEC`; no `module_init/module_exit`.
- Dependencies/integration: special-case integration into `rc-core`/CEC code, described in comments as intentionally not loadable on demand due to async context restrictions.
- Risks/study notes: some CEC opcodes needing extra parameters are intentionally not mapped to keys; also, extended “play function” subcodes are encoded as composite integers like `0x6005`, which is a notable ABI detail.
