# Research: sources/bpf-next/drivers/irqchip/qcom-irq-combiner.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/qcom-irq-combiner.c`
Purpose: Qualcomm ACPI-only interrupt combiner driver that ORs multiple status bits into one parent interrupt while keeping per-bit software enable masks. Important symbols are `struct combiner`, `struct combiner_reg`, `combiner_handle_irq()`, ACPI resource walkers `count_registers_cb`/`get_registers_cb`, and the simple local irqchip that only toggles software-enabled bits. Dependencies are ACPI generic-register resources, one parent IRQ from `platform_get_irq()`, and a linear irqdomain. Integration role: probe counts/register-maps the combiner status registers, computes total IRQ count from register widths, creates the domain, and installs a chained handler on the parent. Risks/study notes: hardware has read-only status registers here, so masking is software-only; unexpected active-but-disabled bits are logged ratelimited.
