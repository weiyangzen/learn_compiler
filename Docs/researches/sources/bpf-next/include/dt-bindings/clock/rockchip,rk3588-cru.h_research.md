# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rk3588-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rk3588-cru.h`
RK3588 clock binding is an enormous flat ABI surface with top-level shared clocks, extensive media/PCIe/USB/audio groups, PMU clocks, and SCMI clock IDs. The important symbols are the many `_ROOT`, `_PRE`, `_SRC`, `_FRAC`, and `_MCLKOUT` stages that encode the hardware clock tree; the primary risk is namespace confusion and typo regression in such a large list.
