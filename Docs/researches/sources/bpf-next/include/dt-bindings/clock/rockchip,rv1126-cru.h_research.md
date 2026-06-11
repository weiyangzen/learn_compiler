# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rv1126-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rv1126-cru.h`
RV1126 full clock/reset ABI: PMUCRU clocks, main CRU clocks, count macros, and large soft-reset banks. The file cleanly separates PMU and main clock spaces, then groups resets by `cru_softrst_con*`; the risk is high typo surface and cross-domain confusion, but the category comments make it tractable.
