# Research: sources/bpf-next/drivers/input/keyboard/omap-keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/omap-keypad.c`
- Purpose: legacy OMAP1 MPUIO keypad driver using IRQ plus tasklet/timer-based rescans.
- Important symbols/config: global state (`keypad_state`, `kp_enable`, `kp_cur_group`, global `kp_tasklet`); `omap_kp_scan_keypad()` manually drives columns via MPUIO registers; tasklet diffs new state and reports keys from matrix keymap, with optional old board “group” filtering via `GROUP_MASK`.
- Dependencies/integration: requires legacy `omap_kp_platform_data`, MPUIO register access, sysfs attribute `enable`, input core with optional repeat.
- Risks/study notes: heavy use of globals means effectively one instance and shared enable/tasklet state; tasklet data is repointed at probe, making multi-device support unsafe; code still carries legacy board-learning mode scaffolding.
