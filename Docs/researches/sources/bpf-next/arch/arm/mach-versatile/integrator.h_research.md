# Research: sources/bpf-next/arch/arm/mach-versatile/integrator.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/integrator.h`
- Purpose: small public header for Integrator machine glue.
- Important symbols: extern `ap_uart_data`; prototypes for `integrator_init_early()`, `integrator_init()`, and `integrator_reserve()`.
- Dependencies/integration: included by AP/CP code.
- Risks/study notes: declarations are broader than the visible implementations in this subset, so some referenced functions are elsewhere.
