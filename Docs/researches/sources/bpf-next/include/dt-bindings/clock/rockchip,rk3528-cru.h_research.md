# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rk3528-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rk3528-cru.h`
Large RK3528 clock binding plus a separate SCMI clock namespace for secure/firmware-mediated resources. The visible organization is one flat main clock ID space with many media/storage/peripheral clocks, then `SCMI_*` IDs for secure services; the risk is assuming those SCMI IDs belong to the same provider as the raw CRU IDs.
