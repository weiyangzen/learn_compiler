# Research: sources/bpf-next/arch/arm64/include/asm/cpu_ops.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cpu_ops.h`
Purpose: abstract CPU bring-up/hotplug backend interface. Key symbols: `struct cpu_operations` with `cpu_init/prepare/boot/postboot` and hotplug callbacks, plus `init_cpu_ops()` and `get_cpu_ops()`. Depends on DT/ACPI enable-method selection elsewhere; integrates as the platform hook layer for secondary CPU lifecycle. Risks/study: hotplug semantics differ by backend, so each callback’s failure contract matters.
