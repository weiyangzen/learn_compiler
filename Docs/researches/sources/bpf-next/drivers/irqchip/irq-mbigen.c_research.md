# Research: sources/bpf-next/drivers/irqchip/irq-mbigen.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mbigen.c`
- Purpose: HiSilicon MBIGEN v2 wired-to-MSI bridge, creating MSI device domains per child interrupt-controller.
- Important symbols: hwirq/register helpers `get_mbigen_vec_reg/type_reg/clear_reg`, chip callbacks `mbigen_eoi_irq`, `mbigen_set_type`, `mbigen_write_msi_msg`, MSI template `mbigen_msi_template`, OF/ACPI domain creation helpers.
- Dependencies/integration: uses `msi_create_device_irq_domain()` over an existing device MSI parent, supports both OF child nodes and ACPI property-driven instantiation.
- Risks: reserved pin range 0-63 is hard-excluded; `mbigen_write_msi_msg()` only updates event ID, assuming doorbell address is pre-encoded in hardware; OF path creates child platform devices and requires each child to expose `num-pins`.
- Study notes: this is a good example of wired interrupts represented as MSI descriptors with device-owned `icookie.value` carrying the requested pin.
