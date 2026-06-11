# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs.host.c`
Purpose: configures DVS grid sizing and converts 6-axis morphing tables into ISP/GDC warp parameter memory. Important symbols: `ia_css_dvs_config`, `ia_css_dvs_configure`, `convert_coords_to_ispparams`, `convert_allocate_dvs_6axis_config`, `store_dvs_6axis_config`. Dependencies: host-data allocation, frame/binary metadata, many DVS/GDC macros, `ia_css_params_store_ia_css_host_data`. Integration/risk: heavy reliance on asserts for geometry invariants, format assumptions (`NV12`/`YUV420` only), and block ordering; pointer arithmetic into packed `gdc_warp_param_mem_s` is layout-sensitive. Study: this is one of the more complex host-side preprocessors, translating user warp grids into hardware-friendly block descriptors.
