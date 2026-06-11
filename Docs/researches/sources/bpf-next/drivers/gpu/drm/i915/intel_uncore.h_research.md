# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_uncore.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore.h`
- Purpose: declares uncore state, forcewake domain enums, MMIO accessor APIs, and inline helpers used by the driver.
- Important symbols: `struct intel_uncore`, `enum forcewake_domain_id/domains`, `intel_uncore_funcs`, raw vs traced accessor macros, `intel_uncore_forcewake_for_reg()`, and wait/register RMW helpers.
- Dependencies/integration: depends on `intel_runtime_pm` assertions, MMIO register abstractions (`i915_reg_t`), and exposes both safe accessors and raw `*_fw` accessors for critical sections.
- Risks/study notes: 64-bit write access is intentionally unsupported and documented as dangerous. Raw accessors bypass tracing/locking/forcewake policy; callers must serialize and manage wake domains. `gsi_offset` is transparently applied by normal raw accessors but not by `raw_reg_read/write` macros.
