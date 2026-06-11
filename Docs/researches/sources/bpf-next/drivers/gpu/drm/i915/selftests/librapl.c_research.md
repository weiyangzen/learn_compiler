# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/librapl.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/librapl.c`
Tiny helper for reading package graphics energy via RAPL MSRs. `librapl_supported()` rejects discrete GPUs (`IS_DGFX`) and otherwise probes availability by attempting an energy read; `librapl_energy_uJ()` reads `MSR_RAPL_POWER_UNIT` and `MSR_PP1_ENERGY_STATUS`, extracts energy units, and converts to microjoules. Dependencies are x86 MSR access and i915 platform detection; integration role is giving selftests a hardware energy counter when integrated graphics expose PP1. Risks: MSR reads are architecture/platform specific, wraparound handling is absent here, and unsupported hardware collapses to `0`, so callers must distinguish “no support” from “zero energy delta.”
