# Research: sources/bpf-next/include/linux/mfd/wm8350/core.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/core.h`
- Purpose: central WM8350 MFD/core header defining register space, common device structure, interrupt helpers, platform data, and low-level IO APIs.
- Important symbols: global register IDs (`WM8350_*`), top-level interrupt/status/mask bits, chip revision IDs, `WM8350_NUM_IRQ`, `WM8350_NUM_IRQ_REGS`, exported `wm8350_regmap`, core state struct `struct wm8350`, and init/IO/IRQ function prototypes.
- Important configuration: `struct wm8350` owns regmap access state, IRQ mask state, auxadc synchronization primitives, and embedded child-function state (`codec`, `gpio`, `hwmon`, `pmic`, `power`, `rtc`, `wdt`); `struct wm8350_platform_data` provides board init callback and IRQ/GPIO numbering.
- Dependencies/integration: includes kernel primitives and child WM8350 headers (`audio.h`, `gpio.h`, `pmic.h`, `rtc.h`, `supply.h`, `wdt.h`), making it the main integration point for the whole WM8350 family.
- Risks: static inline IRQ helpers assume `irq_base` is populated and use `request_threaded_irq()` with `IRQF_ONESHOT`; users must register WM8350 child IRQs relative to the PMIC’s internal numbering, not Linux global IRQs. Lock/unlock state (`unlocked`) implies some registers are write-protected, but policy is not visible here.
- Study notes: this is the architectural anchor for WM8350 research. Read it first to understand ownership, then descend into child headers for subsystem-specific register maps and APIs.
