# Research: sources/bpf-next/include/dt-bindings/clock/cirrus,cs2000-cp.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/cirrus,cs2000-cp.h`
Purpose: CS2000-CP auxiliary output ID definitions. Important symbols: `REF_CLK`, `CLK_IN`, `CLK_OUT`, `PLL_LOCK`. Dependencies/integration: used by DT consumers of the CS2000 clock generator, likely to expose optional auxiliary outputs/status. Risks/study notes: this is not a large clock tree, but a small multi-output device; `PLL_LOCK` is status-like rather than a conventional frequency output.
