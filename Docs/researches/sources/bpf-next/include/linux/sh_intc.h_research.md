# Research: sources/bpf-next/include/linux/sh_intc.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/sh_intc.h`
- Purpose: descriptor language and registration API for SuperH interrupt controllers.
- Important symbols: IRQ/event conversion macros `evt2irq()`/`irq2evt()`, descriptor structs (`intc_vect`, `intc_group`, `intc_mask_reg`, `intc_prio_reg`, `intc_sense_reg`, `intc_subgroup`, `intc_desc`), and helper macros `INTC_VECT`, `INTC_GROUP`, `INTC_HW_DESC`, `DECLARE_INTC_DESC*`.
- Dependencies/configuration: size and behavior depend on `CONFIG_SUPERH`, `CONFIG_CPU_HAS_INTEVT`, `CONFIG_INTC_BALANCING`, `CONFIG_SMP`, and `CONFIG_INTC_USERIMASK`.
- Integration role: platform interrupt controllers are described declaratively, then registered with `register_intc_controller()`; runtime helpers support priority changes and enum-to-IRQ lookup.
- Risks: descriptor arrays encode raw register addresses, field widths, and enum ordering; mistakes are data-driven and likely hard to debug because the framework assumes tables are correct.
- Study notes: `_INTC_SIZEOF_OR_ZERO`/`_INTC_ARRAY` use `_Generic` to tolerate `NULL` array arguments in macro-built descriptors.
