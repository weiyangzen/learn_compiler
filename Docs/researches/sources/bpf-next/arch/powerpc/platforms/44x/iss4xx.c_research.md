# Research: sources/bpf-next/arch/powerpc/platforms/44x/iss4xx.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/iss4xx.c`
Purpose: ISS 4xx simulator / PPC47x platform support with dynamic interrupt-controller selection and SMP spin-table bring-up.
Key symbols/config: `iss4xx_of_bus`, `iss4xx_init_irq()`, optional MPIC path, SMP helpers `smp_iss4xx_setup_cpu()` / `smp_iss4xx_kick_cpu()`, `iss_smp_ops`, `define_machine(iss4xx)`.
Dependencies/integration: depends on OF interrupt-controller discovery, UIC/MPIC support, MMU feature checks, and `cpu-release-addr` spin tables for secondary CPUs.
Risks/study notes: top-level IRQ-controller detection is runtime/DT-based; SMP boot assumes linear mapping of the spin table and only supports the spin-table method.
