# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-common.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-common.h`
Purpose: master header for `rkisp1`, defining feature flags, device topology objects, buffer containers, capture/stats/params/resizer/CSI/ISP structs, helper APIs, and ISR/register entry points. Important symbols include `struct rkisp1_device`, `struct rkisp1_capture`, `struct rkisp1_mbus_info`, `rkisp1_has_feature()`, `rkisp1_path_count()`, and the register access helpers `rkisp1_{read,write}`.

Dependencies/integration: shared across the whole `rkisp1` driver and binds Linux media, vb2, control, PM-domain, and platform concepts into one device model. Risks/study notes: many behaviors are encoded as feature bits instead of separate drivers, so reading any `.c` file requires checking `rkisp1->info->features` first.
