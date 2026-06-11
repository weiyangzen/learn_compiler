# Research: sources/bpf-next/arch/powerpc/include/asm/perf_event_server.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/perf_event_server.h`
- Purpose: classic/server Power PMU description interface.
- Important symbols/config: `struct mmcr_regs`, `struct power_pmu` with constraint/alternative/MMCR callback hooks, PMU flag bits (`PPMU_*`), sysfs attribute helper macros, and registration API.
- Dependencies/integration: perf core, PMU-specific driver code, MMCR programming logic, branch-history support, and sysfs event exposure all depend on this contract.
- Risks/study notes: the long comment on constraint encoding is essential; event scheduling correctness depends on understanding select/add/NAND fields, not just function signatures.
