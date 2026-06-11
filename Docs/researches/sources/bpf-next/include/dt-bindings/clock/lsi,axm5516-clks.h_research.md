# Research: sources/bpf-next/include/dt-bindings/clock/lsi,axm5516-clks.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/lsi,axm5516-clks.h`
AXM5516 binding lists PLLs, divisors, derived clocks, and final outputs in a compact flat namespace. It is consumed by the Axxia clock driver; study is easiest if you track the progression `PLL -> DIV -> final clock`, since names like `FAB_PLL`, `FAB_DIV`, and `FAB` are deliberately layered.
