# Research: sources/bpf-next/include/drm/bridge/dw_dp.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/drm/bridge/dw_dp.h`
Minimal platform contract for a Synopsys DesignWare DP bridge. It defines pixel-mode constants, `dw_dp_plat_data` (`max_link_rate`, `pixel_mode`), and `dw_dp_bind()`. Study note: the API surface is intentionally narrow, so actual policy and resource lifetime live in the implementation side not shown here.
