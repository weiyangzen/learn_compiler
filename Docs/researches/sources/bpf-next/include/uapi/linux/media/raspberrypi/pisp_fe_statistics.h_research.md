# Research: sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_fe_statistics.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_fe_statistics.h`
- Purpose: Defines binary layouts for FE-produced statistics buffers: AGC, AWB, CDAF, and floating zones.
- Important symbols/deps: Size macros (`PISP_FLOATING_STATS_NUM_ZONES`, `PISP_AGC_STATS_NUM_BINS`, `PISP_AWB_STATS_SIZE`, `PISP_CDAF_STATS_SIZE`) determine array footprints; aggregate ABI is `struct pisp_statistics`.
- Integration/risk/study notes: These structs are DMA/output buffer contracts, not just metadata; array sizes are large and fixed, so buffer allocation must match exactly; study how zone counts and row sums map to FE stats config fields in `pisp_fe_config.h`.
