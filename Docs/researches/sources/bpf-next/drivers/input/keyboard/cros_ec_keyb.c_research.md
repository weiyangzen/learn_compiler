# Research: sources/bpf-next/drivers/input/keyboard/cros_ec_keyb.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/cros_ec_keyb.c`
- Purpose: ChromeOS EC keyboard driver that receives matrix/button/switch events from the EC event protocol and converts them into Linux input events, with optional ghost filtering and Fn-layer remapping.
- Important symbols/config: `struct cros_ec_keyb`; non-matrix map `cros_ec_keyb_bs[]`; doubled-row keymap scheme for Fn mappings; notifier callback `cros_ec_keyb_work()`; firmware properties for matrix size, `google,needs-ghost-filter`, and `function-row-physmap`.
- Dependencies/integration: tightly coupled to `cros_ec_device`, EC host commands (`EC_CMD_MKBP_INFO`), matrix-keypad helpers, notifier chains, sysrq handling, and Vivaldi function-row support.
- Risks: ghost handling is coarse and drops the whole state snapshot when ghosting is detected; Fn-map behavior depends on a specially shaped keymap with extra rows; suspend-time events are discarded unless wake is enabled; supported switch/button presence is queried dynamically from the EC.
- Study notes: matrix and non-matrix inputs are split into separate `input_dev`s; resume explicitly re-queries switch state because switches are level-like and easy to miss during suspend; `setkeycode` recomputes whether the Fn layer is active.
