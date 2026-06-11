# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7723.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7723.c`
Same pattern as SH7722, but for `pfc-sh7723` with resource window `0xa4050100-0xa405016f`. Its role is to publish the SoC-specific PFC MMIO region to the pinctrl/pfc subsystem during early arch init. Dependencies and risks are identical: hard-coded address map, no runtime probing, no functional logic beyond registration.
