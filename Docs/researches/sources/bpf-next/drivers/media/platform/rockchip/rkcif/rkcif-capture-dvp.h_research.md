# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.h`
Purpose: exports the DVP capture backend API and SoC match-data descriptors. Important symbols are `rkcif_px30_vip_dvp_match_data`, `rkcif_rk3568_vicap_dvp_match_data`, and the lifecycle/ISR entry points `rkcif_dvp_{register,unregister,isr}`.

Dependencies/integration: includes only `rkcif-common.h`, so it is the minimal public contract used by `rkcif-dev.c`. Study note: this header is intentionally thin; most behavior is encoded in the match-data structures defined in the `.c` file.
