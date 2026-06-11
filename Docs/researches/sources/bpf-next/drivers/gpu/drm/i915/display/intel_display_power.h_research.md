# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power.h

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power.h`
- Purpose: public interface and core types for display power-domain management.
- Important symbols: `enum intel_display_power_domain` defines the logical domains; `struct i915_power_domains` holds runtime state; `struct intel_display_power_domain_set` supports batched acquisition/release; `INTEL_WAKEREF_DEF` is the unchecked placeholder wakeref.
- API surface: initialization/lifecycle (`intel_power_domains_*`), domain acquisition/release (`intel_display_power_get*`, `intel_display_power_put*`, async flush), debug dump, platform port/AUX-to-domain mapping, and DBUF slice update.
- Compile-time behavior: `CONFIG_DRM_I915_DEBUG_RUNTIME_PM` changes the release API. With debug enabled, true tracked wakerefs are required; otherwise `intel_display_power_put()` is an inline wrapper over `intel_display_power_put_unchecked()`.
- Convenience macros: `POWER_DOMAIN_PIPE`, `POWER_DOMAIN_TRANSCODER`, `for_each_power_domain`, and RAII-style `with_intel_display_power*` macros.
- Dependencies: Linux mutex/workqueue, forward declarations for display types, and the power-well layer via later includes in implementation files.
- Integration role: this header is the main contract consumed by display feature code that needs safe register access under power gating.
- Risks: the enum ordering is semantically significant; the comment explicitly requires pipe/transcoder/port domain instances to stay consecutive so arithmetic mapping macros remain valid.
- Study notes: the header explains the abstraction boundary well: logical domains here, concrete wells in `intel_display_power_well.h`, and platform mappings in `intel_display_power_map.c`.
