# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.c`
- Purpose/integration: Submission helpers for privileged and non-privileged GSC HECI packets via the GSCCS engine, plus MTL header construction.
- Key symbols/deps/risks: `intel_gsc_uc_heci_cmd_submit_packet()` emits `GSC_HECI_CMD_PKT` directly in a request; `intel_gsc_uc_heci_cmd_submit_nonpriv()` emits the same packet into a caller-owned batch buffer under GEM WW locking; `intel_gsc_uc_heci_cmd_emit_mtl_header()` formats the transport header and special-cases PXP session bits. Risks are timeout-heavy behavior, reliance on request-start latency heuristics, and caller responsibility for valid VMA/command storage on the non-privileged path.
