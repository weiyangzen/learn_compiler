# Research: sources/bpf-next/drivers/gpu/drm/i915/display/g4x_dp.h

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_dp.h`
- Purpose: public interface for the G4x-era DP implementation.
- Important symbols: declarations for `vlv_get_dpll()`, `g4x_dp_port_enabled()`, and `g4x_dp_init()`.
- Dependencies: `i915_reg_t`, forward declarations for display/encoder/pipe types, and the `I915` build guard pattern.
- Integration role: allows the rest of the driver to call DP helpers when `I915` is enabled, while providing harmless stubbed inline fallbacks otherwise.
- Risks: the non-`I915` stubs intentionally discard real behavior; callers must not assume these helpers exist outside the full driver build.
- Study notes: minimal header, mostly useful for mapping external entry points back to `g4x_dp.c`.
