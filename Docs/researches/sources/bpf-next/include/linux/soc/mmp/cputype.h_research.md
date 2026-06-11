# Research: sources/bpf-next/include/linux/soc/mmp/cputype.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mmp/cputype.h`
- Purpose: CPU/chip-ID detection helpers for MMP2/MMP3.
- Important symbols: external `mmp_chip_id` and predicates `cpu_is_mmp2()`, `cpu_is_mmp3()`, `cpu_is_mmp3_a0()`, `cpu_is_mmp3_b0()`.
- Dependencies/integration: relies on `read_cpuid_id()` and build-time machine config symbols such as `CONFIG_MACH_MMP2_DT`.
- Risks/study notes: detection combines CPUID class bits with board-populated `mmp_chip_id`; either source being wrong breaks identification.
