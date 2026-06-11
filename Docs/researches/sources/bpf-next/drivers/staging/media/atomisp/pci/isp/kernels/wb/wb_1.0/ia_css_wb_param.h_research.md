# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb_param.h`
Defines the packed ISP WB register block: common `gain_shift` plus four channel gains. This is pure ABI data with no logic. Study note: all fields are signed `s32`, even though conceptual gains are nonnegative fixed-point values.
