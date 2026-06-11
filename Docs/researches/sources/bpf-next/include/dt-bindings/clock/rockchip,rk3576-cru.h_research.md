# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rk3576-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rk3576-cru.h`
Very large RK3576 binding spanning standard clocks, secure clocks, SCMI clocks, and IOC-routed output clocks. It is clearly multi-domain (`TOP`, `BUS`, `DDR`, `VI`, `VO`, `PMU`, `SECURE`) and consumers must know which namespace they are in; visible maintenance risk is real, including a duplicated `CLK_SAI4_MCLKOUT_TO_IO` definition with the same value `575`.
