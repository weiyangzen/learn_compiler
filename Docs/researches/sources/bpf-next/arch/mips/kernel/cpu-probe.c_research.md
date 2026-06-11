# Research: sources/bpf-next/arch/mips/kernel/cpu-probe.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cpu-probe.c`
- Purpose: main CPU feature/ISA/cache/TLB/FPU/virtualization capability detection for modern MIPS families.
- Important symbols: boot-arg toggles (`nodsp`, `nohtw`, `noftlb`), config decoders `decode_config0..5`, family-specific `cpu_probe_*` functions, `cpu_probe`, `cpu_report`, MMID disable path.
- Dependencies/integration: consumes CP0 config space, vendor-specific registers, feature macros, FPU/MSA probing, ELF platform strings, exception-space reservation, and virtualization guest capability probing.
- Risks/study notes: this is central architecture feature synthesis. Small mis-detections cascade into ABI, TLB, FPU, and scheduler behavior. The FTLB/MMID probing and family quirks are especially subtle.
