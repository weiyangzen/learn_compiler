# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.h`
- Purpose/integration: Public declarations and packet/header structs for GSC HECI submission.
- Key symbols/deps/risks: Defines `struct intel_gsc_mtl_header`, HECI client IDs, session-handle flag bits, latency constant, and `struct intel_gsc_heci_non_priv_pkt`. Visible study note: `intel_gsc_uc_heci_cmd_emit_mtl_header()` is declared twice, which is harmless but redundant and easy to drift.
