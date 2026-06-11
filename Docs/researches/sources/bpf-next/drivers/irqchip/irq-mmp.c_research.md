# Research: sources/bpf-next/drivers/irqchip/irq-mmp.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mmp.c`
- Purpose: Marvell MMP ICU interrupt controller support, including root ICU and secondary mux interrupt domains.
- Important symbols: `struct icu_chip_data`, `icu_mask_ack_irq/mask/unmask`, `icu_mux_irq_demux()`, `mmp_init_bases()`, root handlers `mmp_handle_irq()/mmp2_handle_irq()`, mux init `mmp2_mux_of_init()`.
- Dependencies/integration: OF-only, linear domains, root ICU installs exception handler; mux controllers chain off a cascade IRQ and expose additional linear domains.
- Risks: global fixed-size `icu_data[MAX_ICU_NR]` and `max_icu_nr`; mux “reg” property is historically offsets, not normal bus addresses; root IRQ numbering uses created mappings and stores first mapping as `virq_base`.
- Study notes: file mixes several SoC generations with different route bits and top-level pending register formats; secondary ICUs are handled by software demux over status/mask windows.
