# Research: sources/bpf-next/drivers/input/keyboard/imx_keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/imx_keypad.c`
- Purpose: matrix keypad controller driver for i.MX KPP hardware, with software debounce and row/column scanning.
- Important symbols/config: register set `KPCR/KPSR/KDDR/KPDR`; state tracking in `matrix_stable_state` vs `matrix_unstable_state`; scan logic in `imx_keypad_scan_matrix()`, debounce FSM in timer `imx_keypad_check_for_events()`, IRQ front-end `imx_keypad_irq_handler()`.
- Dependencies/integration: uses `matrix_keypad_build_keymap()`, clock control, platform MMIO IRQ resources, and input open/close hooks to enable scanning only while active; noirq suspend/resume preserves wake capability.
- Risks/study notes: debounce is timer-based and relies on repeated stable scans; open-time sanity check errors out if rows all read active; hardware-specific timing (`udelay(2/5)`) is critical and likely fragile across clocking or electrical issues.
