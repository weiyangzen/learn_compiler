# Research: sources/bpf-next/drivers/base/regmap/regmap-irq.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-irq.c`
- Purpose/integration: implements the generic “regmap-backed irq_chip” layer, managing mask/wake/type/config shadow buffers, IRQ domain creation, threaded parent IRQ handling, and sync paths between software state and hardware registers. Key entry points are `regmap_add_irq_chip_fwnode()`, `regmap_add_irq_chip()`, `regmap_del_irq_chip()`, devm wrappers, and helper exports like `regmap_irq_get_irq_reg_linear()` and `regmap_irq_set_type_config_simple()`.
- Risks/study notes: this file is stateful and subtle: correctness depends on `num_regs`, `reg_stride`, `irq_reg_stride`, `ack`/`mask`/`wake` base semantics, `status_invert`, `status_is_level`, optional main-status fanout, and whether bulk status reads are legal. Failure handling is mostly best-effort after setup, and masked-IRQ ack rules (`init_ack_masked`, `clear_on_unmask`, `clear_ack`, `ack_invert`) are easy places for storms or missed interrupts if chip descriptors are wrong.
