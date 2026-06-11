# Research: sources/bpf-next/include/dt-bindings/reset/rockchip,rk3588-cru.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3588-cru.h`
Purpose: Massive RK3588 reset binding covering top, audio, buses, DDR channels, RKNN/NPU, storage, PCIe, SATA, multimedia, display, GPU, security, PMU, and SCMI-secure subsets. Important symbols include both normal `SRST_*` and secure `SCMI_SRST_*` namespaces, plus many per-channel DDR and pipeline resets. Dependencies/integration: one of the most complex reset ABIs here; DTS may reference CRU or SCMI-secure reset domains depending on ownership. Risks/study notes: secure and non-secure reset namespaces overlap conceptually but not numerically; mixing providers is a real hazard.
