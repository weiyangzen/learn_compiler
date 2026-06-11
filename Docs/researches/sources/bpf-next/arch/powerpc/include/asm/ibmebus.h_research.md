# Research: sources/bpf-next/arch/powerpc/include/asm/ibmebus.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ibmebus.h`
- Purpose: IBM PowerPC eBus driver model declarations.
- Important symbols: `ibmebus_bus_type`, `ibmebus_register_driver()`, `ibmebus_unregister_driver()`, `ibmebus_request_irq()`, `ibmebus_free_irq()`.
- Dependencies/integration: built on platform-driver, OF-device, and interrupt APIs; exposes an alternate bus integration path.
- Risks/study notes: IRQ request API uses an `ist` value directly rather than a Linux virq, which is an interface detail worth tracing in implementation.
