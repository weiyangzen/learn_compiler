# Research: sources/bpf-next/arch/openrisc/kernel/prom.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/prom.c`
- Purpose: early device-tree scan wrapper.
- Important symbols: `early_init_devtree(void *params)`.
- Dependencies/integration: calls `early_init_dt_scan` and enables memblock resize; invoked from early setup.
- Risks/study notes: assumes `params` is already reachable and passes both virtual and physical pointer forms.
