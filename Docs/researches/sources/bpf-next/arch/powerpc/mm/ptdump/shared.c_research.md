# Research: sources/bpf-next/arch/powerpc/mm/ptdump/shared.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/shared.c`
Generic non-Book3S64 ptdump flag decoder used by multiple PPC MMUs. It formats read/write/exec/present/coherent/guarded/dirty/accessed/write-through/no-cache/special bits into printable labels and publishes a uniform `pg_level[]`.

Integration role is shared diagnostic formatting for 44x, e500, and Book3S_32. There is no logic beyond bit-to-string mapping.
