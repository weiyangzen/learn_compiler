# Research: sources/bpf-next/include/linux/mfd/wm8994/core.h

Source group: `group-003783-1e546778dc47`
Grouped report: `Docs/researches/groups/group-003783-1e546778dc47_research.md`

## `sources/bpf-next/include/linux/mfd/wm8994/core.h`
Purpose: core WM8994/WM8958/WM1811 MFD interface, defining the main device state object plus inline regmap and IRQ helpers.

Important symbols/configuration: `enum wm8994_type` distinguishes silicon families; `struct wm8994` aggregates platform data, revision IDs, regmap, IRQ plumbing, suspend state, and regulator supply handles. Helper APIs wrap regmap access: `wm8994_reg_read`, `wm8994_reg_write`, `wm8994_bulk_read`, `wm8994_bulk_write`, `wm8994_set_bits`. IRQ helpers `wm8994_request_irq`/`wm8994_free_irq` are thin wrappers over regmap-IRQ virtual IRQs. Counts like `WM8994_NUM_GPIO_REGS`, `WM8994_NUM_LDO_REGS`, `WM8994_NUM_IRQ_REGS` and logical IRQ indices `WM8994_IRQ_*` define the core interrupt namespace.

Dependencies: mutex, interrupt, regmap, and public platform data from `wm8994/pdata.h`; forward declarations for regulator and IRQ-domain types.

Integration role: shared backbone header for WM8994-family child drivers, consolidating access patterns and shared device state.

Risks: `wm8994_reg_read()` returns either a negative error or a positive register value, so callers must not treat nonnegative return as pure status. `wm8994_bulk_write()` uses `regmap_raw_write()` with `count * sizeof(u16)`, so callers must pass word count, not byte count. `wm8994_request_irq()` hardcodes `IRQF_TRIGGER_RISING`; systems needing different trigger semantics rely on lower layers or external GPIO handling.

Study notes: the most important practical detail is the regmap-IRQ indirection; logical `WM8994_IRQ_*` values are not Linux IRQ numbers until translated through `irq_data`.
