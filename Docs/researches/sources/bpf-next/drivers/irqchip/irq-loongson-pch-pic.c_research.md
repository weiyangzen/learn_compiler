# Research: sources/bpf-next/drivers/irqchip/irq-loongson-pch-pic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-pch-pic.c`
- Purpose: PCH PIC controller mapping wired PCH interrupts into HT vectors, with hierarchical parent allocation and per-source polarity/edge programming.
- Important symbols: `struct pch_pic`, mapping table `table[]`, `pch_pic_domain_translate()`, `pch_pic_alloc()`, `pch_pic_set_type()`, `pch_pic_reset()`, ACPI helpers including `find_pch_pic()`.
- Dependencies/integration: hierarchical domain whose parent is HT vector space; writes vector IDs into `PCH_INT_HTVEC()` and route bytes into `PCH_INT_ROUTE()`. ACPI path can also cascade LPC setup.
- Risks: dynamic `table[]` assignment means hwirq numbering is software-defined and stateful per allocation order; globals `pch_pic_priv[]`, `pch_pic_handle[]`, `nr_pics` coordinate multi-PIC systems; suspend saves only mask/polarity/edge, not routing table state explicitly.
- Study notes: this is a translation layer rather than a simple status/mask chip; “real” hardware bit positions and Linux hwirqs are decoupled by `table[]`.
