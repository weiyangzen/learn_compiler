# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rk3506-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rk3506-cru.h`
RK3506 clock-only binding with PLLs and a large set of bus, peripheral, audio, PMU, and VIO clocks. The file is dominated by matrix/fractional/root naming (`*_MATRIX*`, `CLK_FRAC_*`, `*_ROOT`, `OUT2IO`), which implies a layered mux/divider topology; study it by subsystem, because similarly named fractional and matrix clocks are easy to confuse.
