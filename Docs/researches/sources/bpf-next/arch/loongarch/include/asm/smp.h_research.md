# Research: sources/bpf-next/arch/loongarch/include/asm/smp.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/smp.h`
- Purpose/keys: SMP operations table, CPU topology maps, CPU-number/logical-ID mappings, IPI action IDs, secondary boot data, and wrappers for call-function IPIs and hotplug hooks.
- Deps/role: core SMP control plane for bring-up, IPI routing, topology exposure, and hotplug.
- Risks/notes: `raw_smp_processor_id()` is VDSO-protected; mapping arrays start invalid and are later firmware-populated, so early ordering matters.
