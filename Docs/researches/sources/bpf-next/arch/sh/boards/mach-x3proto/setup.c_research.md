# Research: sources/bpf-next/arch/sh/boards/mach-x3proto/setup.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boards/mach-x3proto/setup.c`
Purpose: board file registering X3 prototype devices and wiring their IRQs/GPIO-backed keys. Key symbols: platform devices/resources for `heartbeat`, `smc91x`, `r8a66597_hcd`, `m66592_udc`, `gpio-keys`; `x3proto_init_irq()`, `x3proto_devices_setup()`, `x3proto_setup()`, `mv_x3proto`. Dependencies/integration: depends on `x3proto_gpio_setup()`, `x3proto_gpio_chip`, ILSEL APIs, SMP ops, and several subsystem platform-data structs. Risks/study notes: device IRQ resources are filled dynamically from `ilsel_enable()`, setup order matters because GPIO setup happens only after IRL/ILSEL reconfiguration, and failure after some ILSEL allocations does not unwind them.
