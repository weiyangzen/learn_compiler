# Research: sources/bpf-next/include/uapi/linux/media/amlogic/c3-isp-config.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/media/amlogic/c3-isp-config.h`
- Purpose: driver-specific V4L2 ISP parameter/statistics ABI for the Amlogic C3 ISP.
- Important symbols: max-zone constants; stats structs for AWB/AE/AF; `c3_isp_stats_info`; parameter block version/type enums; per-block config structs (`awb_gains`, `awb_config`, `ae_config`, `af_config`, `pst_gamma`, `ccm`, `csc`, `blc`); `C3_ISP_PARAMS_MAX_SIZE`; `c3_isp_params_cfg`.
- Dependencies/configuration: builds on generic `linux/media/v4l2-isp.h`; aliases generic block header/flags and uses explicit alignment attributes. Kernel-only `static_assert` checks compatibility with `v4l2_isp_params_buffer`.
- Integration role: userspace submits frame-parameter blocks and receives statistics buffers for 3A algorithms through a driver-specific yet generic-V4L2-ISP-shaped ABI.
- Risks: many numeric fields are fixed-point (`Q4.8`, `Q4.12`) or bounded by hardware-specific maxima; the parameter buffer is concatenated variable blocks, so `header.type`, `header.size`, zeroed reserved fields, and total `data_size` must all be coherent.
- Study notes: read this in two halves: statistics memory layout first, then the block-based parameters format. The comments document intended tap points and scaling/coordinate domains better than the field names do.
