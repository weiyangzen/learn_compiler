# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_wa.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_wa.c`
- Purpose: centralizes display workaround application and workaround-presence predicates. `intel_display_wa_apply()` eagerly programs a small set of platform-specific registers, while `__intel_display_wa()` answers “does this platform/step need WA X?” for a larger catalog.
- Important details: dependencies are register helpers from `intel_de.h`, register names from `intel_display_regs.h`, and platform/stepping predicates from `intel_step.h`; the predicate switch is keyed by `enum intel_display_wa` and mixes display version, platform booleans, stepping ranges, and PCH type checks. Risks/study notes: this table is maintenance-sensitive because enum order and switch coverage must stay synchronized, and defaulting to a warning means missing entries are caught only at runtime.
