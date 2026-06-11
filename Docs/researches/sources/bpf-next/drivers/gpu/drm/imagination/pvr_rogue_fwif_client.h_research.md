# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_client.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_client.h`
- Purpose: client-side command/register payload definitions for geometry, fragment, compute, and transfer workloads, plus high-level command flags and PM freelist sizing.
- Important symbols: DM flag macros (`ROGUE_GEOM_FLAGS_*`, `ROGUE_FRAG_FLAGS_*`, `ROGUE_COMPUTE_FLAG_*`, `ROGUE_TRANSFER_FLAGS_SINGLE_CORE`); per-DM register blocks (`rogue_fwif_geom_regs`, `frag_regs`, `compute_regs`, `transfer_regs`); command structs (`rogue_fwif_cmd_geom/frag/compute/transfer`).
- Dependencies/integration: includes `pvr_rogue_fwif_shared.h`; geometry/fragment commands begin with shared kernel-patchable prefixes (`rogue_fwif_cmd_geom_frag_shared`), while compute/transfer use `rogue_fwif_cmd_common`. Ends with inclusion of the client layout checker header.
- Integration role: defines the payload format userspace or upper driver layers submit for per-job execution, with comments marking feature/BRN-conditional fields that are only meaningful on certain cores.
- Risks/study notes: many fields are conditionally used by feature/BRN presence but structurally always present, so producers must know which values are valid for a given GPU. The “shared block must be first” rule is a key ABI constraint for kernel-side patching of FW addresses.
