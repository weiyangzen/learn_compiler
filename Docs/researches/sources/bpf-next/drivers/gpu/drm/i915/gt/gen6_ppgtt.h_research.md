# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_ppgtt.h

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_ppgtt.h`
Purpose: type/macros/prototypes for gen6 PPGTT.
Key symbols: `struct gen6_ppgtt`, index/count helpers, `gen6_for_each_pde` and `gen6_for_all_pdes`, plus pin/create/enable prototypes.
Dependencies/integration: supports the C implementation and callers that need safe typed access to `struct gen6_ppgtt`.
Risks/study notes: macro iteration mutates `start`/`length`, which is explicitly documented and worth watching during maintenance.
