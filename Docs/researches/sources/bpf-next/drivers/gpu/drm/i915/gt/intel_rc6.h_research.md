# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rc6.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rc6.h`
- Purpose: exported RC6 lifecycle and residency API.
- Important symbols/configuration: init/fini, park/unpark, sanitize/enable/disable, residency accessors, BIOS C6 check.
- Dependencies/integration: works with opaque `struct intel_rc6`, `enum intel_rc6_res_type`, and debugfs/seq printing.
- Risks/study notes: thin header; semantics are mostly in `intel_rc6.c`.
