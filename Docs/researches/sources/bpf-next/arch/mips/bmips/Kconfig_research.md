# Research: sources/bpf-next/arch/mips/bmips/Kconfig

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bmips/Kconfig`
Purpose: built-in DTB choice menu for generic BMIPS kernels when firmware does not provide a DTB. Important config: `DT_NONE` plus multiple Broadcom/board-specific `DT_*` options selecting `BUILTIN_DTB`. Integration: feeds DTB build and fallback logic in BMIPS boot. Study note: `DT_NONE` here does not mean “no DTBs built”; downstream Makefiles still build a bundle for selection/fallback.
