# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_llc.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_llc.h`
- Purpose: public interface for LLC setup/teardown.
- Important symbols/configuration: `intel_llc_enable()`, `intel_llc_disable()`.
- Dependencies/integration: opaque `struct intel_llc`; implementation lives in `intel_llc.c`.
- Risks/study notes: intentionally tiny surface; all state lives in surrounding GT types.
