# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_klvs_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_klvs_abi.h`
- Purpose/integration: Defines generic GuC KLV packing and the currently known self-config, scheduling-policy, context-policy, and workaround KLV IDs.
- Key symbols/deps/risks: Important keys include H2G/G2H CTB addresses/sizes, per-context scheduling quantum/preemption/priority, and workaround KLVs like serialized RA mode. This file is protocol vocabulary rather than logic; correctness depends on callers supplying matching lengths and value formats.
