# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt.h`
- Purpose: exported CRT helper API, with no-op stubs when `I915` is not enabled.
- Important symbols/configuration: `intel_crt_port_enabled()`, `intel_crt_init()`, `intel_crt_reset()`.
- Dependencies/integration: used by display init and state-check paths; the conditional stub pattern avoids ifdefs at call sites.
- Risks/study notes: the `#ifdef I915` split makes the header dual-use in modular builds, so callers can compile cleanly without the CRT implementation.
