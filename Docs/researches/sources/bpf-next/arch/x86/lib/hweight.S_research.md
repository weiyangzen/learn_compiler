# Research: sources/bpf-next/arch/x86/lib/hweight.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/hweight.S`
Assembly software popcount implementations `__sw_hweight32` and, on x86-64, `__sw_hweight64`. Both use classic parallel bit-counting masks and multiply-fold reduction rather than ISA popcnt instructions. They are exported for generic bitops consumers. Study note: this is pure fallback logic; the absence of 32-bit `__sw_hweight64` here is intentional and documented.
