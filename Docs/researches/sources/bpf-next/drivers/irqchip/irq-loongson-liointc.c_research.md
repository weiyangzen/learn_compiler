# Research: sources/bpf-next/drivers/irqchip/irq-loongson-liointc.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-liointc.c`
- Purpose: Loongson Local IO Interrupt Controller driver for 32 local IRQs distributed across up to 4 parent interrupt lines and 4 cores.
- Important symbols: `struct liointc_priv`, `liointc_chained_handle_irq()`, `liointc_set_type()`, `liointc_suspend()/resume()`, `liointc_domain_xlate()`, `liointc_init()`. `map_cache[]` programs routing of each source to parent/core.
- Dependencies/integration: uses generic-chip helpers (`irq_alloc_domain_generic_chips`), depends on platform CPU-ID helpers and `loongson_sysconf.boot_cpu_id`, and under ACPI cascades further into `htvec_acpi_init()`.
- Risks: several globals (`parent_irq[]`, `parent_int_map[]`, `liointc_handle`) make instance handling stateful; revision 2 remaps per-core ISR windows opportunistically by `reg-names`; erratum handling hardcodes fake pending bit 10.
- Study notes: the domain is linear but trigger behavior is delegated through generic-chip alt chip types; the core/parent routing model is more complex than simple mask/ack controllers.
