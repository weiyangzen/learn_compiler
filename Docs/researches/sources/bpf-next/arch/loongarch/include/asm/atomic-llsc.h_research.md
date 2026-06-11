# Research: sources/bpf-next/arch/loongarch/include/asm/atomic-llsc.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/atomic-llsc.h`
Fallback atomic backend built from `ll.w`/`sc.w` retry loops. It only provides relaxed 32-bit operations, explicitly errors out for `CONFIG_64BIT`, and relies on macro generation for add/sub/bitwise fetch ops. Integration is the no-AMO architecture path; study the retry structure and note that higher-level ordering must come from wrappers/barriers, not this file.
