# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rk808.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rk808.h`
Minimal PMIC clock-output binding for RK808. It exports only `RK808_CLKOUT0` and `RK808_CLKOUT1`, so integration is simply DT consumers selecting one of the PMIC’s two output clocks; the only real requirement is numeric stability.
