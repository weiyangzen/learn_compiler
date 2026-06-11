# Research: sources/bpf-next/drivers/mfd/wm831x-irq.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm831x-irq.c`
- Purpose: nested IRQ controller implementation for WM831x PMIC interrupts, including GPIO IRQ type programming and top-level threaded dispatch.
- Important symbols/config: `wm831x_irqs[]` maps logical IRQs to primary interrupt bits, status register offsets, and masks; `wm831x_irq_chip` implements mask/unmask/type ops; `wm831x_irq_thread()` reads `WM831X_SYSTEM_INTERRUPTS`, lazily reads secondary status registers, acknowledges them, and dispatches nested IRQs through an `irq_domain`; `wm831x_irq_init()` masks all sources, creates legacy or linear IRQ domains, programs IRQ output mode, and requests the threaded parent IRQ.
- Dependencies/integration: called from `wm831x_device_init()`, consumed by AUXADC/touch/regulator/GPIO/etc. subdevices via exported IRQ numbers/resources; uses regmap helper wrappers and pdata knobs like `irq_base` and `irq_cmos`.
- Risks: `wm831x_irq_set_type()` only actively configures GPIO IRQs up to `WM831X_IRQ_GPIO_11`, so higher GPIO IRQs are effectively treated as internal-only in this code path; level-trigger emulation only runs when `primary == WM831X_GP_INT`, so mixed GPIO+non-GPIO top-level events can skip the polling loop; IRQ-domain/descriptor cleanup is not visible in `wm831x_irq_exit()`.
- Study notes: touch IRQs are handled as a fast-path outside the generic descriptor loop, and the driver simulates level semantics in software by re-reading `WM831X_GPIO_LEVEL`.
