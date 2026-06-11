# Research: sources/bpf-next/include/linux/reset/sunxi.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/reset/sunxi.h`
Purpose: Allwinner sun6i reset initialization declaration. Like `socfpga.h`, it exposes only `sun6i_reset_init()` for early init integration. The role is arch/platform boot wiring rather than reusable runtime API. Risk surface is minimal in the header itself.
