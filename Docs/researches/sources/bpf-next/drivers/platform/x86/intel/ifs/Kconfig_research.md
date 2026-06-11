# Research: sources/bpf-next/drivers/platform/x86/intel/ifs/Kconfig

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ifs/Kconfig`
- Purpose: config switch for Intel In-Field Scan support.
- Important configuration: requires Intel x86 SMP 64-bit CPUs.
- Integration role: builds `intel_ifs` module, exposing low-level CPU validation interfaces.
- Risks/study notes: Kconfig help already signals runtime dependency on Intel-provided scan images.
