# Research: sources/bpf-next/arch/loongarch/include/asm/crash_reserve.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/crash_reserve.h`
Crash-kernel reservation constraints. It fixes `CRASH_ALIGN` at 2 MiB, caps low crash addresses at 4 GiB, and sets high limit from `memblock_end_of_DRAM()`. Integration is kdump/kexec memory planning; study note is the asymmetric low/high bound handling.
