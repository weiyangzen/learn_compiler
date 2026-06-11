# Research: sources/bcc/libbpf-tools/drsnoop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/drsnoop.c`
- Purpose/role: configures PID/TID/duration/extended mode, resolves `vm_zone_stat` when needed, selects raw vs BTF tracepoints, and prints direct-reclaim events.
- Key points: extended mode loads kallsyms and passes `vm_zone_stat` address into rodata; `handle_event` converts reclaimed pages and optional free pages to readable columns. Risks/study notes: the extra free-memory column is only as accurate as the passed symbol address and page-size conversion.
