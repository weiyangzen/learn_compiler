# Research: sources/bpf-next/drivers/input/keyboard/pmic8xxx-keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/pmic8xxx-keypad.c`
- Purpose: Qualcomm PMIC keypad matrix driver for PM8058/PM8921-style hardware with recent/old scan buffers and ghost-key detection.
- Important symbols/config: register protocol around `KEYP_CTRL`, `KEYP_SCAN`, `KEYP_RECENT_DATA`, `KEYP_OLD_DATA`; synchronous read sequence in `pmic8xxx_chk_sync_read()`/`pmic8xxx_kp_read_matrix()`; event-count handling in `pmic8xxx_kp_scan_matrix()` distinguishes one event, two gray-coded events, and overflow/loss; separate stuck-key IRQ path.
- Dependencies/integration: parent regmap from PMIC MFD, DT matrix properties plus scan-delay/row-hold/debounce, matrix keymap helper, two IRQs (`sense` and `stuck`), input open/close enables/disables controller.
- Risks/study notes: matrix bits are active-low, so scan code paths invert semantics carefully; ghost-key detection suppresses reporting on ambiguous multi-key patterns; timing parameters are tightly constrained and quantized to hardware-supported units.
