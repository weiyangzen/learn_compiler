# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_sseu.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_sseu.c`
- Purpose: updates per-context RPCS/SSEU configuration, either lazily for idle contexts or by submitting an ordered kernel request to patch a live context image.
- Important symbols: `intel_context_reconfigure_sseu()`, `gen8_modify_rpcs()`, `gen8_emit_rpcs_config()`.
- Dependencies: context pinning, kernel request creation, remote-request serialization, GGTT offsets into LRC state, MI store command emission, and `intel_sseu_make_rpcs()`.
- Integration role: control path for per-context EU/slice partitioning, implemented by writing the context image field `CTX_R_PWR_CLK_STATE`.
- Risks: only valid on Gen8+; live-context modification depends on remote ordered request submission and correct state offset calculation.
- Study notes: this is a compact example of “modify another context via a kernel request” rather than direct CPU writes.
