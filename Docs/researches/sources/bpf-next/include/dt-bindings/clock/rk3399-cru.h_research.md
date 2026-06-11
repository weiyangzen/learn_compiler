# Research: sources/bpf-next/include/dt-bindings/clock/rk3399-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3399-cru.h`
RK3399 CRU/PMUCRU ABI header: it enumerates core PLLs/clocks, bus clocks (`SCLK`/`DCLK`/`ACLK`/`PCLK`/`HCLK`), PMU-local clocks, and large reset banks (`SRST_*`). The numbering is sparse and register-bank-shaped rather than sequential, so DT clock/reset specifiers and Rockchip CRU drivers must match these exact values; the main risk is misindexing across the very large mixed main-CRU/PMU namespace.
