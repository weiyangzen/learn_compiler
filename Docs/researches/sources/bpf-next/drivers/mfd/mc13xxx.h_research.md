# Research: sources/bpf-next/drivers/mfd/mc13xxx.h

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mc13xxx.h`
- Private core header: defines `MC13XXX_NUMREGS`, IRQ geometry (`MC13XXX_IRQ_REG_CNT`, `MC13XXX_IRQ_PER_REG`), variant descriptors, and the central `struct mc13xxx` containing regmap, regmap-IRQ state, mutexes, IRQ number, flags, and ADC state.
- Study note: this header explains why the core can be bus-agnostic; transport drivers only need to fill `regmap`, `variant`, and `irq` before calling `mc13xxx_common_init()`.
