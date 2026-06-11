# Research: sources/bpf-next/fs/xfs/scrub/rtsummary.h

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtsummary.h`
Purpose: defines `struct xchk_rtsummary`, buffer layout, and repair hook declaration for rt summary scrub/repair. Important fields are geometry/reservation state, `xrep_tempexch` under repair builds, `prep_wordoff`, and flexible `words[]`; study note: together with `rtbitmap.h`, this header shows the common scrub pattern of xfile-backed synthesized metadata plus optional temp-exchange state for repair.
