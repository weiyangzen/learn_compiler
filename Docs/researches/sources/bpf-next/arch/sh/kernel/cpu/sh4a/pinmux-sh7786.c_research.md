# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7786.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7786.c`
Same registration pattern for `pfc-sh7786`, exporting `0xffcc0000-0xffcc008f` to the PFC core. There is no logic beyond resource declaration and `arch_initcall`. Study note: compare this window with the much larger interrupt and USB setup in `setup-sh7786.c` if tracing full SoC bring-up.
