# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-kmsg.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-kmsg.c`
- Purpose: registers a panic-time kmsg dumper that forces the OPAL console to flush buffered output.
- Important symbols/config: `kmsg_dump_opal_console_flush()`, `opal_kmsg_dumper`, `opal_kmsg_init()`, `KMSG_DUMP_PANIC`.
- Dependencies: kmsg dumper framework and `opal_flush_console(0)`.
- Integration role: small reliability hook so panic messages are more likely to reach the firmware-managed console after normal pollers stop.
- Risks: only handles panic dumps; non-panic reasons are ignored by design.
- Study notes: this file does not dump messages itself, it only flushes the firmware console path.
