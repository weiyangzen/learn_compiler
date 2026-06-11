# Research: sources/bpf-next/include/linux/byteorder/big_endian.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/byteorder/big_endian.h`
Purpose: big-endian wrapper selecting the generic byteorder helpers after importing the UAPI definitions. It also emits a config warning if `CONFIG_CPU_BIG_ENDIAN` is absent. Integration role is architecture/configuration selection. Risk/study note: the `#warning` makes build misconfiguration explicit rather than silently wrong.
