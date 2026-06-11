# Research: sources/bpf-next/drivers/irqchip/irq-orion.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-orion.c`
- Purpose: Marvell Orion interrupt controller support for both the main SoC interrupt controller and the bridge/cascaded controller.
- Important symbols: `orion_handle_irq()` iterates generic chips and drains pending bits; `orion_irq_init()` sizes the domain from `of_address_count()` and allocates generic chips; `orion_bridge_irq_handler()` is a chained demux; `orion_bridge_irq_startup()` clears stale cause bits before unmask.
- Dependencies/config: heavily uses generic-chip helpers (`irq_alloc_domain_generic_chips`, `irq_gc_*` callbacks), OF resource parsing, chained parent IRQ mapping, and memory-mapped cause/mask registers.
- Integration role: main controller becomes the root exception handler via `set_handle_irq()`, while bridge instances sit below a parent IRQ via `irq_set_chained_handler_and_data()`.
- Risks: init paths use `panic()` for main controller failures but error returns for bridge failures, so behavior differs sharply; `request_mem_region()`/`ioremap()` are unmanaged early-init resources; cause registers are serviced by `__fls()`, so ordering is highest-bit-first.
- Study notes: useful example of when generic-chip infrastructure is a good fit: repeated 32-line banks with mostly identical mask/unmask semantics.
