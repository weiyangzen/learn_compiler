# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-common.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-common.c`
Purpose: shared lookup/helpers for `rkisp1`, mainly the supported mbus-code table, crop adjustment helpers, and black-level register permutation for Bayer patterns. Important symbols are `rkisp1_formats[]`, `rkisp1_mbus_info_get_by_{index,code}()`, `rkisp1_sd_adjust_crop{,_rect}()`, and `rkisp1_bls_swap_regs()`.

Dependencies/integration: consumed by CSI, ISP, capture, and likely other blocks for format validation and geometry normalization. Study note: the mbus table is the authoritative mapping from media-bus code to pixel encoding, MIPI DT, bus width, Bayer pattern, and pad direction.
