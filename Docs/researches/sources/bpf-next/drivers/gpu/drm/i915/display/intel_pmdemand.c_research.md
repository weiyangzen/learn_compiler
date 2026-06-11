# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pmdemand.c

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pmdemand.c`
- Purpose: maintains and programs display PM Demand state on newer platforms, as a global atomic object derived from bandwidth, DBUF, CDCLK, pipe clocks, and active PHY usage.
- Important symbols/configuration: `struct pmdemand_params`, `struct intel_pmdemand_state`, `intel_pmdemand_init`, `intel_pmdemand_atomic_check`, `intel_pmdemand_pre_plane_update`, `intel_pmdemand_post_plane_update`, `intel_pmdemand_program_dbuf`, and the internal `intel_pmdemand_update_params()` max-merging logic. Platform gating starts at `DISPLAY_VER(display) >= 14`, with Xe3 (`>= 30`) using different pipe/dbuf field handling.
- Dependencies: hooks into i915 global atomic state machinery, CDCLK/BW/DBUF state providers, connector/encoder state, display MMIO helpers (`intel_de_*`), wait queues/mutexes, and hardware register definitions in `intel_display_regs.h`.
- Integration role: computes PM demand parameters during atomic check, locks/serializes a global object when needed, then issues register programming before and after plane updates so firmware/PUnit sees conservative values during transitions and final values after commit.
- Risks: concurrency is a major theme. When modesets are not allowed, the code falls back to lock-only behavior and merges against current register state to avoid underprogramming. Timeouts on PM demand completion are possible. `params.scalers = 7` is intentionally pessimistic, so this may overstate demand. Non-Type-C PHY counting is explicit and easy to misread.
- Study notes: the key design idea is two-phase programming. Pre-plane update uses max(old,new,current) values to stay safe while hardware is in transition; post-plane update narrows to max(new,current). Also note the two workarounds: `INTEL_DISPLAY_WA_14016740474` at init and polling on display version 20 (`Wa_14024400148` comment).
