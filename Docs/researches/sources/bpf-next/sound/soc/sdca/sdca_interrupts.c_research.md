# Research: sources/bpf-next/sound/soc/sdca/sdca_interrupts.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_interrupts.c`
- Purpose: Shared SDCA interrupt framework built on `regmap_irq`, mapping SDCA control interrupt positions to threaded handlers for function status, jack detect, HID, and FDL.
- Key symbols: `sdca_irq_allocate()` creates the regmap IRQ chip; `sdca_irq_populate_early()` registers pre-card FDL IRQs; `sdca_irq_populate()` registers function/component IRQs; handlers delegate to `sdca_fdl_process()`, `sdca_hid_process_report()`, and `sdca_jack_process()`.
- Dependencies/integration: central coordination point between device-level IRQ chip, parsed controls’ `interrupt_position`, per-function components, and feature helpers.
- Risks/study notes: IRQ ownership is per-function but stored in one device-wide `sdca_interrupt_info`; duplicate-position handling is “first requester wins”; PM behavior is delicate, especially the special-case FDL path that may run during system resume without ordinary runtime-PM waits.
