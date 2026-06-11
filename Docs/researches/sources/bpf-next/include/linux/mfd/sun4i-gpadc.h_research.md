# Research: sources/bpf-next/include/linux/mfd/sun4i-gpadc.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/sun4i-gpadc.h`
Sunxi GPADC core register/bitfield header with control, FIFO/IRQ, temperature, and touchscreen-related definitions plus the parent device struct. Important integration points are SoC-specific variants of `CTRL1` channel-selection semantics, shared IRQ identifiers for FIFO/temp, and the autosuspend delay constant. Risk is variant drift: macros with similar names differ between sun4i/sun6i/sun8i, so drivers must pick the right set per compatible.
