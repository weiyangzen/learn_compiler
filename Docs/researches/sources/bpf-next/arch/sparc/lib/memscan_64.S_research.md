# Research: sources/bpf-next/arch/sparc/lib/memscan_64.S

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/lib/memscan_64.S`
Sparc64 assembly implementations of `__memscan_zero` and `__memscan_generic`/`memscan`. `__memscan_zero` has an alignment prologue, then an 8-byte scanning loop using `HI_MAGIC`/`LO_MAGIC` zero-byte detection and `ldxa ... ASI_PL`; `__memscan_generic` is a simple byte loop over a target character.

Exports come from `<linux/export.h>`, so these routines are ABI-visible helpers for generic kernel string/memory code. Main risks are heavy dependence on SPARC64 alignment, alternate address spaces, branch-delay control flow, and subtle end-pointer semantics when size is exhausted or a zero byte is found.
