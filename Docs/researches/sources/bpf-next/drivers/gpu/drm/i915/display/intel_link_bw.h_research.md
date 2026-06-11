# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_link_bw.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_link_bw.h`
Purpose: link-bandwidth limit struct and exported helpers for atomic check/reduction/debugfs. Important symbols: `struct intel_link_bw_limits` with `link_dsc_pipes`, `bpp_limit_reached_pipes`, and per-pipe `max_bpp_x16`. Integration role: common data model for all shared-link bandwidth negotiation. Study note: units are explicitly 1/16 bpp.
