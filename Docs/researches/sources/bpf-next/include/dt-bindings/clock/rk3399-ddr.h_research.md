# Research: sources/bpf-next/include/dt-bindings/clock/rk3399-ddr.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3399-ddr.h`
Small RK3399 DDR timing-bin enum for DDR3 speed grades. It defines `DDR3_*` ordinals plus `DDR3_DEFAULT`, so any DDR init/firmware consumer must interpret the same numeric table; visible risk is comment drift, including the `DDR3_1866J` comment that still says `DDR3-1600 (10-10-10)`.
