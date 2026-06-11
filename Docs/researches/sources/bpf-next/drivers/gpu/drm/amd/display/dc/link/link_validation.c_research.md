# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_validation.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_validation.c`
- Purpose: timing/bandwidth validation for links, especially DP bandwidth checks, dongle capability checks, USB4 tunnel bandwidth aggregation, and DP audio hblank-overhead calculations.
- Important symbols: `link_validate_mode_timing`, `dp_link_bandwidth_kbps`, `link_validate_dp_tunnel_bandwidth`, `dp_required_hblank_size_bytes`, and helper logic for dongles and audio layout math.
- Dependencies: uses DP capability/DPIA bandwidth helpers, timing bandwidth calculators, and many capability fields from `dpcd_caps`/dongle descriptors.
- Integration role: policy layer that decides whether a stream timing is supportable on the current link/cable/dongle/tunnel configuration.
- Risks: capability interpretation is dense and branchy, especially for active dongles and FRL/TMDS crossover. Bandwidth math mixes several encodings, units, and fixed-point assumptions; regressions here would manifest as false pass/fail validation.
- Study notes: key split is between mode validation (`link_validate_mode_timing`) and shared formula helpers (`dp_link_bandwidth_kbps`, `dp_required_hblank_size_bytes`). The audio hblank computation is explicitly duplicated from another block per comment.
