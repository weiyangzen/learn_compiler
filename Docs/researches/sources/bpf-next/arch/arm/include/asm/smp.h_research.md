# Research: sources/bpf-next/arch/arm/include/asm/smp.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/smp.h`
Purpose: core ARM SMP declarations for CPU bring-up, IPI handling, and platform SMP ops. Key symbols/config: `raw_smp_processor_id()`, `handle_IPI()`, `smp_init_cpus()`, `set_smp_ipi_range()`, `secondary_start_kernel()`, `struct secondary_data`, `struct smp_operations`, `CPU_METHOD_OF_DECLARE`, `smp_set_ops()`. Dependencies/integration: central scheduler/boot interface for platform SMP backends and OF CPU methods. Risks/study notes: `secondary_data` layout feeds low-level secondary boot code; hotplug members are optional and platform-provided.
