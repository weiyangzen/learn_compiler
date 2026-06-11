# Research: sources/bpf-next/include/dt-bindings/reset/rockchip,rk3576-cru.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3576-cru.h`
Purpose: Very large RK3576 reset table spanning nearly the full SoC: audio, buses, DDR, NPU, storage, PCIe/SATA/UFS/USB, multimedia, display, GPU, PMU. Important symbols use Rockchip’s standard `SRST_*` naming with extensive domain granularity. Dependencies/integration: DT ABI for a broad CRU reset provider; likely consumed by many drivers directly. Risks/study notes: same engine often has BIU, peripheral, core, timer, and PHY resets; review exact path ownership before picking one for driver recovery logic.
