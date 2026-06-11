# Research: sources/bpf-next/arch/um/kernel/kmsg_dump.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/kmsg_dump.c`
- Purpose: crash-time fallback kmsg dumper that writes the ring buffer to stdout when no usable console exists.
- Important symbols: `kmsg_dumper_stdout()`, static `kmsg_dumper`, `kmsg_dumper_stdout_init()`.
- Dependencies/integration: console SRCU iteration, `kmsg_dump_*()` APIs, and UML host `printf`.
- Risks/study notes: dumping is skipped if any usable non-`ttynull` console exists; spinlock + static iterator serialize concurrent dumps.
