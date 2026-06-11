# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dspp.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dspp.c`
Implements two DSPP features: PCC matrix programming and GC LUT upload/enable. Dependencies are the DSPP sub-block bases from catalog and raw register writes through `DPU_REG_WRITE`; risk is straightforward but hardware-sensitive, especially around disabling vs enabling blocks and writing full 512-entry LUTs in order.
