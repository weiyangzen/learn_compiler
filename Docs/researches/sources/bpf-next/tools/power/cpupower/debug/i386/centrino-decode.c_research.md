# Research: sources/bpf-next/tools/power/cpupower/debug/i386/centrino-decode.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/i386/centrino-decode.c`
Purpose: decode SpeedStep/Centrino performance status either from live MSR `0x198` or from a passed raw value.

Important symbols/configuration: `rdmsr()` reads `/dev/cpu/%d/msr`; `decode()` interprets multiplier and millivolts from the low 16 bits; `main()` treats arguments `< MCPU` as CPU IDs and larger values as raw MSR content.

Dependencies: MSR device access and root privileges for live reads.

Integration role: diagnostic aid for older Intel frequency scaling hardware.

Risks/study notes: argument disambiguation is crude; `lseek(fd, msr, SEEK_CUR)` is unusual but works from offset 0; limited to CPUs `< 32`.
