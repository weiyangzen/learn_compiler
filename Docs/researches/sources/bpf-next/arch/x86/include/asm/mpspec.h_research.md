# Research: sources/bpf-next/arch/x86/include/asm/mpspec.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mpspec.h`
- Purpose: public x86 Intel MP specification parsing/support header.
- Key symbols/config: bus/IRQ limits (`MAX_MP_BUSSES`, `MAX_IRQ_SOURCES`), globals like `pic_mode`, `boot_cpu_physical_apicid`, `boot_cpu_apic_version`, MP parse hooks under `CONFIG_X86_MPPARSE`, and `phys_cpu_present_map` helpers.
- Dependencies/integration: works with MP table parsing, APIC discovery, bus typing, and early SMP bring-up.
- Risks: capacity constants differ by 32/64-bit and `CONFIG_BASE_SMALL`; bitmap sizes must align with APIC limits.
- Study notes: complements `mpspec_def.h`, which defines the raw table formats.
