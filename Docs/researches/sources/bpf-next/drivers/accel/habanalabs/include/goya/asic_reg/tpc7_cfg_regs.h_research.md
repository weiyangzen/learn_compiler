# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cfg_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cfg_regs.h`
`TPC7_CFG` provides the TPC7 kernel/config descriptor map: eight kernel tensor descriptor blocks, kernel/TID/SRF/config registers, execution/status controls, QM mirror descriptors, AR/AW user configuration, and MBIST controls. It integrates as the final TPC instance’s main programming surface and visibly matches TPC4–TPC6 structure. Risks/study notes: the mirrored `KERNEL_*` and `QM_*` regions imply two descriptor views; that distinction is likely important when tracing submission versus execution-state ownership.
