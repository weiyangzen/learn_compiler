# Research: sources/bpf-next/arch/x86/lib/copy_user_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/copy_user_64.S`
Provides `rep_movs_alternative`, a fault-aware kernel/user copy routine shaped so call sites can be optimized into `rep movs` on FSRM-capable machines. It has small byte/word paths, a large-copy path using ERMS or `movsq`, and extable fixups that return uncopied bytes in `rcx`. Dependencies are `ALTERNATIVE`, uaccess extable helpers, and x86 copy calling conventions. Risk/study note: the API contract is register-based rather than C-like; accurate fixup accounting is the important semantic, not just raw copy speed.
