# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce100/dce100_hwseq.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce100/dce100_hwseq.h`
Purpose: Public DCE100 hw sequencer header exposing the constructor and the generation-specific bandwidth/power-gating/reset helpers.

Important symbols/configuration: Declares `dce100_hw_sequencer_construct`, `dce100_prepare_bandwidth`, `dce100_optimize_bandwidth`, `dce100_enable_display_power_gating`, and `dce100_reset_surface_dcc_and_tiling`.

Dependencies/integration: Includes `core_types.h` and `hw_sequencer_private.h`, confirming it participates in the core DC hw sequencer object model.

Risks/study notes: This header is small, but it marks the extension points that later code will call through the hwss vtables. The most relevant study path is the interaction between `dce100_reset_surface_dcc_and_tiling` and the HUBP/mem-input implementations used on DCE10.
