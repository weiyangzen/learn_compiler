# Research: sources/bpf-next/arch/sparc/prom/Makefile

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/Makefile`
Purpose: kbuild manifest for SPARC PROM support library. Important configuration: always builds bitness-specific boot/init/misc/console/tree plus `printf.o`; sparc32 adds `memory.o`, `mp.o`, `ranges.o`; sparc64 adds IEEE-1275 support `p1275.o` and `cif.o`. Integration role: centralizes firmware interface objects used early in boot and for runtime PROM services. Risk/study note: file clearly splits old ROM vector and modern CIF-based implementations by architecture width.
