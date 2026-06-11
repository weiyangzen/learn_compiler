# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rk3562-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rk3562-cru.h`
RK3562 clock binding covering PLLs, bus roots, peripheral clocks, media/video clocks, PMU clocks, and secure/non-secure crypto/OTP paths. There are no reset IDs here, so the file is purely a clock-specifier ABI; the main study note is to follow suffixes carefully (`_PRE`, `_FRAC`, `_OUT2IO`, `_ROOT`) because many clocks differ only by pipeline stage.
