# Research: sources/bpf-next/include/linux/of_irq.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_irq.h`
- DT interrupt translation front-end. It handles `interrupts`, `interrupt-parent`, `interrupt-map`, MSI domain helpers, and mapping to Linux IRQ numbers/resources.
- Important symbols/config: `struct of_imap_parser`, `struct of_imap_item`, `of_irq_parse_raw()`, `irq_create_of_mapping()`, `of_irq_parse_one()`, `of_irq_get()`, `of_irq_count()`, `of_imap_parser_init()/one()`, MSI helpers, and `irq_of_parse_and_map()`. `CONFIG_OF_IRQ` gates most runtime implementations; PowerMac legacy workarounds are separately guarded.
- Dependencies/integration: depends on `irqdomain`, resources, `of.h`, and phandle args. This header is the bridge from DT interrupt topology to generic IRQ core and MSI domains.
- Risks/study notes: `child_imap[16]` is intentionally fixed-size and assumes address/interrupt cell totals fit that bound. Stubs often return `0` instead of a negative errno for some query helpers, so probe code must know the semantic difference between “IRQ 0 invalid” and “not supported”.
