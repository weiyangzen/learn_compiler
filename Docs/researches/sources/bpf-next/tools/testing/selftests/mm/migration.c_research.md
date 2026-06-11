# Research: sources/bpf-next/tools/testing/selftests/mm/migration.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/migration.c`
- Purpose/integration: stress-tests migration-entry code paths by moving pages back and forth across NUMA nodes while threads or child processes continuously read them.
- Key points: fixture setup discovers two NUMA nodes and spawns `nthreads - 1` workers, `migrate()` loops on `move_pages(..., MPOL_MF_MOVE_ALL)` for 20 seconds, and variants cover private/shared anon, THP, and hugetlb mappings; dependencies are libnuma, `numaif.h`, `thp_settings.h`, `prctl(PR_SET_PDEATHSIG)`, and long-running timing; risks/study notes: migration is treated as best-effort with retries, so failures can reflect environment pressure as much as MM bugs.
