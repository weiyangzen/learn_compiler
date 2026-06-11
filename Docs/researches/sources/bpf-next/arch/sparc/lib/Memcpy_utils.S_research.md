# Research: sources/bpf-next/arch/sparc/lib/Memcpy_utils.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/Memcpy_utils.S`
Utility object of exception-return helpers for memcpy/user-copy templates, especially the M7/NG4-style code that faults deep inside VIS or ASI paths. Important symbols are `__restore_asi_fp`, `__restore_asi`, and the large set of `memcpy_retl_*` stubs that adjust `%o0` based on bytes already copied before restoring `%asi` and optionally calling `VISExitHalf`. Dependencies are `linux/linkage.h`, `asm/asi.h`, and `asm/visasm.h`; main risk is name-based ABI coupling, since template assembly hardcodes these labels.
