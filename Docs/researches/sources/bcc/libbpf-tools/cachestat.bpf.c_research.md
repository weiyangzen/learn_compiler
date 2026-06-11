# Research: sources/bcc/libbpf-tools/cachestat.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cachestat.bpf.c`
- Purpose/role: counts page-cache hits/misses/dirties using whichever kernel hooks are available, storing counters in BSS globals.
- Key points: globals `total`, `misses`, and `mbd` are incremented/decremented from fentry, kprobe, and writeback tracepoint variants; there are no explicit maps beyond default BSS handling. Risks/study notes: the algorithm estimates cache hits indirectly, so negative/intermediate counters are possible and must be normalized in userspace.
