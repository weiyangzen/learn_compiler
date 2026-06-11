# Research: sources/bpf-next/arch/loongarch/include/asm/entry-common.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/entry-common.h`
Very small entry glue header. It only includes `asm/stacktrace.h` so common entry code can use `on_thread_stack()`. Integration role is dependency shaping for entry code.
