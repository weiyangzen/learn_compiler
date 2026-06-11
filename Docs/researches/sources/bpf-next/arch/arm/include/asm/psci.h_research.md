# Research: sources/bpf-next/arch/arm/include/asm/psci.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/psci.h`
Purpose: exposes PSCI-backed SMP operations and availability probe. Key symbols/config: `psci_smp_ops`, `psci_smp_available()` gated by `CONFIG_SMP && CONFIG_ARM_PSCI`. Dependencies/integration: platform SMP init can switch to PSCI method. Risks/study notes: simple capability surface; real logic lives in PSCI implementation code.
