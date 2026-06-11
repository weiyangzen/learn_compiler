# Research: sources/bpf-next/include/dt-bindings/reset/rockchip,rk3528-cru.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3528-cru.h`
Purpose: Large RK3528 CRU reset map covering CPU, buses, DDR, multimedia, PCIe, USB, audio, and display blocks. Important symbols are the dense `SRST_*` enumeration and consistent subsystem naming for BIU/core/peripheral slices. Dependencies/integration: one DT-facing reset namespace for the RK3528 CRU. Risks/study notes: many logical blocks have several associated resets; “PO”, “P”, “H”, “A”, “M”, and core variants should be treated as separate clock/reset domains, not aliases.
