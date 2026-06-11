# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc_1_2.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc_1_2.c`
Provides an alternate DSC implementation for DSC 1.2-era hardware with different register layout and more explicit wrapper/encoder programming. Key logic is `_dsc_calc_output_buf_max_addr()`, `dpu_hw_dsc_config_1_2()`, packed threshold writes, and always-available pingpong binding; risks are mode-dependent slice-count adjustment, native 420/422 handling doubling effective BPP, and the many packed RC threshold fields.
