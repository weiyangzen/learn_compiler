# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_mcr.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_mcr.h`
- Purpose: public MCR API and steering iteration helpers.
- Important symbols: declarations above plus macros `_HAS_SS` and `for_each_ss_steering`.
- Dependencies/integration: consumed by workaround, fault, debugfs, and topology-sensitive code.
- Risks/study notes: DSS/subslice steering differs pre/post Xe_HP (`IP_VER(12,55)`), so the helper macro encodes a subtle topology/steering distinction.
