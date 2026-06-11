# Research: sources/bpf-next/drivers/of/irq.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/irq.c`
- Purpose: resolves DT interrupt descriptions into Linux IRQ mappings, including `interrupt-parent`, `interrupt-map`, MSI parent/domain discovery, and interrupt-controller init ordering.
- Important symbols/config: `irq_of_parse_and_map()`, `of_irq_find_parent()`, `of_irq_parse_raw()`, `of_irq_parse_one()`, `of_irq_get()`, `of_irq_init()`, `of_msi_xlate()`, `of_msi_get_domain()`. Includes workaround list `of_irq_imap_abusers`.
- Dependencies/integration: depends on live OF APIs, IRQ domain core, `of_private.h`, device hierarchy, and phandle parsing; returns `-EPROBE_DEFER` when IRQ domains are not registered yet.
- Risks/study notes: reference management is central and mostly manual; `interrupt-map` parsing is sensitive to `#address-cells`/`#interrupt-cells` and mask math; some controllers intentionally bypass generic `interrupt-map` handling; `of_irq_init()` topologically processes controllers by parent links and can leave partially initialized state on callback failures.
