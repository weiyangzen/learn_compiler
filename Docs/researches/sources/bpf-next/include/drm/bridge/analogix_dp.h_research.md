# Research: sources/bpf-next/include/drm/bridge/analogix_dp.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/drm/bridge/analogix_dp.h`
Platform interface for the Analogix DP core. It defines supported SoC types, a helper `is_rockchip()`, `analogix_dp_plat_data` with panel/encoder/connector hooks and power/attach/mode callbacks, plus probe/bind/suspend/CRC/AUX accessors. Risks are platform callback completeness and connector ownership, especially when `skip_connector` is set.
