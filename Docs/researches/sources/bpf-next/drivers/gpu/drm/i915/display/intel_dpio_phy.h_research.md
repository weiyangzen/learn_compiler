# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpio_phy.h

Source group: `group-001659-8e3485372030`
Grouped report: `Docs/researches/groups/group-001659-8e3485372030_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpio_phy.h`
- Purpose: public interface for DPIO PHY helpers and the small `enum dpio_channel` / `enum dpio_phy` taxonomy used across display code.
- Important symbols/configuration: exported APIs cover BXT PHY mapping and state, CHV/VLV signal programming and resets, and VLV/CHV pipe/port-to-PHY lookup helpers. `DPIO_PHY0..2` and `DPIO_CH0/1` are the shared identifiers that back the mapping tables in `intel_dpio_phy.c`.
- Dependencies: only forward declarations and `linux/types.h`; implementation lives in `intel_dpio_phy.c`.
- Integration role: included by DPLL code and other display enable/disable paths so they can remain decoupled from the implementation details of each PHY family.
- Risks: the `#else` stub section compiles everything to no-ops/default values when `I915` is unset. That is intentional, but it can hide call-site assumptions if code is reused in a different build context.
- Study notes: the header mirrors the implementation’s platform split cleanly: BXT helpers, then VLV/CHV mapping, then CHV/VLV programming hooks.
