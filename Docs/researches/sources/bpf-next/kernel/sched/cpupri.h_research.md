# Research: sources/bpf-next/kernel/sched/cpupri.h

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpupri.h`
- Purpose: defines the RT CPU-priority index structures and public API.
- Important symbols: `CPUPRI_*` constants, `struct cpupri_vec { count, mask; }`, `struct cpupri { pri_to_cpu[], cpu_to_pri; }`, and the exported find/set/init/cleanup prototypes.
- Dependencies/integration: shared by RT and deadline balancing code via root-domain state.
- Risks/study notes: `cpu_to_pri` is dynamically allocated and uses `CPUPRI_INVALID` initialization; consumers need to respect the publish rules implemented in `cpupri_set()` rather than manipulating masks directly.
