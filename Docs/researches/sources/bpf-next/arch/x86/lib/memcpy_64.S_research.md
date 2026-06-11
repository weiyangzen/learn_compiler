# Research: sources/bpf-next/arch/x86/lib/memcpy_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/memcpy_64.S`
64-bit `__memcpy`/`memcpy` implementation with FSRM fast-string alternative and a manual fallback `memcpy_orig`. The fallback chooses forward/backward copy based on overlap-like address ordering heuristics, uses 32-byte unrolled blocks, and handles 16/8/4/1-3 byte tails carefully; symbols are exported and aliased for PIC/memfunc use. Dependencies include `ALTERNATIVE` on `X86_FEATURE_FSRM`. Study note: although named `memcpy`, the fallback contains backward-copy logic to avoid false-dependence penalties, which is unusual but visible in the code.
