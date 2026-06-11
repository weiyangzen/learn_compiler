# Research: sources/bpf-next/arch/x86/lib/memmove_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/memmove_64.S`
64-bit `__memmove`/`memmove` implementation with overlap detection, ERMS/FSRM alternatives for forward cases, `movsq` fast paths for aligned large copies, and manual forward/backward block/tail handling otherwise. Important symbols are `__memmove` and its exported alias `memmove`. Dependencies are `ALTERNATIVE_2` and CPU feature flags `ERMS`/`FSRM`. Study note: unlike `memcpy_64.S`, overlap correctness is the primary contract here, so the early address-range test is the key branch.
