# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_tc.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tc.h`
- Purpose: public interface and shared enum definitions for Type-C display-port management.
- Important symbols: `enum intel_tc_pin_assignment` with detailed pin/cable signaling documentation, plus public helpers for mode queries, lane-count queries, link ownership, reset work, suspend/init/cleanup, and debug info.
- Dependencies: only forward declarations here; implementation is in `intel_tc.c`.
- Integration role: defines the contract used by DDI/DP code and other display components to interact with TC ports without knowing platform internals.
- Risks: the enum values are explicitly register ABI and must remain fixed; changing them would break decoding of `PORT_TX_DFLEXPA1` / `TCSS_DDI_STATUS`.
- Study notes: the extensive comments on pin assignments are important because later code maps those raw values directly into maximum lane count and link capability decisions.
