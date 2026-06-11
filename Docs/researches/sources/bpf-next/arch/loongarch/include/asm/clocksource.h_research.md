# Research: sources/bpf-next/arch/loongarch/include/asm/clocksource.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/clocksource.h`
Thin forwarding header to VDSO clocksource definitions. Its only role is exposing `asm/vdso/clocksource.h` under the normal arch include path. No local logic; study the VDSO header for actual behavior.
