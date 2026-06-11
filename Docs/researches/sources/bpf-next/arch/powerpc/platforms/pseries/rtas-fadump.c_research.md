# Research: sources/bpf-next/arch/powerpc/platforms/pseries/rtas-fadump.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/rtas-fadump.c`
- Purpose: firmware-assisted dump backend for PowerVM, covering registration, activation discovery, dump processing, CPU-note reconstruction, sysfs/proc reporting hooks, and dump invalidation.
- Key symbols/config: dump layout is carried in `struct rtas_fadump_mem_struct`; `rtas_fadump_init_mem_struct()` builds the section table, `rtas_fadump_register()/unregister()/invalidate()` drive `ibm,configure-kernel-dump`, and `rtas_fadump_process()` validates captured regions then rebuilds ELF CPU notes from RTAS register-save records.
- Dependencies/integration/risk: depends on generic fadump infrastructure (`struct fw_dump`, `fadump_*` helpers), RTAS calls, flat-device-tree properties, and the companion header’s ABI structs/macros. Study notes: section-count math is explicit to satisfy firmware, boot-memory accounting includes hole size separately, and processing tolerates unknown region types for backward compatibility but rejects invalid core dump sections.
