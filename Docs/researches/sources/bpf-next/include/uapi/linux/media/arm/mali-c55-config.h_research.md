# Research: sources/bpf-next/include/uapi/linux/media/arm/mali-c55-config.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/media/arm/mali-c55-config.h`
- Purpose: ARM Mali-C55 ISP userspace ABI for capabilities, statistics layout, and block-based ISP parameter programming.
- Important symbols: capability control `V4L2_CID_MALI_C55_CAPABILITIES` plus `MALI_C55_GPS_*`; statistics structs (`mali_c55_ae_1024bin_hist`, `mali_c55_ae_5bin_hist`, `mali_c55_awb_average_ratios`, `mali_c55_af_statistics`, `mali_c55_stats_buffer`); parameter block type enums; numerous block structs for AEXP histograms/weights, digital gain, AWB gains/config, mesh shading config/selection; `MALI_C55_PARAMS_MAX_SIZE`.
- Dependencies/configuration: depends on V4L2 controls and generic `v4l2-isp` block-header definitions. Many structs are `packed`, reflecting hardware buffer layout.
- Integration role: supports rich ISP control from userspace 3A/image pipelines, with statistics returned in hardware-native packed formats and parameters submitted as typed blocks.
- Risks: several stats fields use custom floating-point or fixed-point encodings; mesh shading layout is large and bit-packed; some config combinations can silently bias statistics toward only subsets of Bayer components, as the comments warn for AEXP decimation.
- Study notes: this header is unusually well documented. The most important learning points are the histogram packing rules, the AWB acceptance-region semantics, and the mesh-shading memory layout/blending model.
