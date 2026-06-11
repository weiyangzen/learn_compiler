# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_client_check.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_client_check.h`
- Purpose: compile-time layout verifier for the client command/register structs defined in `pvr_rogue_fwif_client.h`.
- Important symbols: `OFFSET_CHECK`/`SIZE_CHECK` assertions for all register blocks and DM command structs, including exact offsets for arrays like `pbe_word` and optional BRN-related fields.
- Dependencies/integration: included from the client header after struct definitions; depends on `linux/build_bug.h`.
- Risks/study notes: this file shows which parts of the client submission ABI are frozen. Large structs like `rogue_fwif_frag_regs` have dense fixed layout, so even small type or alignment changes will break compatibility immediately.
