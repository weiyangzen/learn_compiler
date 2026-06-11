# Research: sources/bpf-next/arch/powerpc/platforms/microwatt/setup.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/microwatt/setup.c`
Purpose: Microwatt machine definition and basic boot hooks.

Important symbols/configuration: `microwatt_init_IRQ()` uses `xics_init()`, `microwatt_probe()` optionally starts SMP setup, `microwatt_setup_arch()` enables RNG, `microwatt_idle()` executes `wait` after `prep_irq_for_idle_irqsoff()`, and `define_machine(microwatt)`.

Dependencies: OF platform population, XICS, udbg, Microwatt RNG/SMP helpers.

Integration role: top-level platform registration for Microwatt SoCs.

Risks: power-save path uses raw `wait` with minimal surrounding logic; correctness depends on generic idle prep helper. Probe always returns success once compatible.

Study notes: the platform deliberately offloads most work to generic XICS and OF-default population.
