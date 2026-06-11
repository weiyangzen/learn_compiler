# Research: sources/bpf-next/drivers/input/touchscreen/wm831x-ts.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/wm831x-ts.c`
- Purpose: touchscreen driver for the WM831x PMIC-integrated touchscreen controller.
- Important symbols/config: dual-IRQ state machine with `wm831x_ts_pen_down_irq()` and `wm831x_ts_data_irq()`, plus `pd_data_work` that flips which IRQ is enabled; platform data may override IRQ numbers/flags, pressure enablement, five-wire mode, and current selection (`isel`).
- Dependencies: WM831x MFD register/IRQ APIs, platform data from the parent PMIC device, threaded IRQs, input core.
- Integration role: input `open()` enables the touch block and conversions, data IRQ reports X/Y/(pressure), pen-down IRQ switches the controller into sample mode, and `close()` tears the controller back to pen-detect state.
- Risks/study notes: correctness depends on the PD<->DATA IRQ handoff workqueue; five-wire mode disables pressure by construction; resource management is manual `request_threaded_irq()`/`free_irq()` rather than devm.
