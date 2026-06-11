# Research: sources/bpf-next/tools/lib/api/cpu.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/cpu.h`
- Purpose: public declaration for CPU frequency helper.
- Important symbols: `int cpu__get_max_freq(unsigned long long *freq);`
- Dependencies: none.
- Integration role: exported libapi header.
- Risks: API contract does not document units; callers must infer from sysfs (`kHz` on typical systems).
- Study notes: paired only with `cpu.c` in this subset.
