# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_verify.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_verify.c`
- Purpose: post-modeset verification layer that cross-checks software atomic state against live hardware state and internal consistency.
- Important symbols: `intel_modeset_verify_crtc()`, `intel_modeset_verify_disabled()`, `verify_crtc_state()`, `verify_encoder_state()`, `verify_connector_state()`, `intel_pipe_config_sanity_check()`.
- Dependencies: DRM atomic iteration helpers, CRTC state dump/compare helpers, watermark/DPLL verification, FDI dotclock calculation, encoder `get_hw_state()` and config readout.
- Integration role: debug/validation path after modesets. It verifies connector attachment, encoder enablement, actual pipe activity, and pipe configuration equivalence, then dumps mismatches for diagnosis.
- Risks: allocates fresh hardware state and re-reads registers, so verification quality depends on readout fidelity; some platform exceptions are hardcoded (`i830` active-pipe quirk); warnings detect but do not recover.
- Study notes: useful companion to `intel_modeset_setup.c`: setup makes inherited state safe, verify checks steady-state correctness after later commits.
