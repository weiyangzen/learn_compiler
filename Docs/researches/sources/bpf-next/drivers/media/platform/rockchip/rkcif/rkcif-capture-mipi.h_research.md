# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.h`
Purpose: declares the MIPI capture backend interface and the RK3568 match-data descriptor. Important symbols are `rkcif_rk3568_vicap_mipi_match_data` and `rkcif_mipi_{register,unregister,isr}`.

Dependencies/integration: used by `rkcif-dev.c` to compose the platform driver. Study note: like the DVP header, the real hardware contract is mostly encoded in the exported match-data struct.
