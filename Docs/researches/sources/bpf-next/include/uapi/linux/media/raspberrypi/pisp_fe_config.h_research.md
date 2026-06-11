# Research: sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_fe_config.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_fe_config.h`
- Purpose: UAPI for Raspberry Pi PiSP front-end configuration, covering sensor/input ingest, decompression/decompanding, defect correction, statistics generation, optional crop/downscale/compress on two output branches, and related DMA settings.
- Important symbols/deps: Depends on `pisp_common.h` and `pisp_fe_statistics.h`; key control enum is `pisp_fe_enable` with branch-indexed helper macros, plus `pisp_fe_dirty`; top-level ABI is `struct pisp_fe_config`, which embeds stats/output/input buffers, block configs, per-output `struct pisp_fe_output_branch_config ch[2]`, and dirty flags.
- Integration/risk/study notes: Many fields are hardware-facing packed structs, so userspace/kernel must agree exactly on sizes and branch ordering; placeholder `spare1` shows ABI reservation for future decimate config; study the split between global enables, stats regions, output AXI config, and per-branch crop/downscale/compress because partial updates are driven by dirty masks.
