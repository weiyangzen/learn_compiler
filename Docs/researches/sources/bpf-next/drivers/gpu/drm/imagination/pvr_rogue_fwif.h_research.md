# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif.h`
- Purpose: main host/firmware ABI header for Rogue, defining log masks, shared control/state structs, command packets, fault/HWR records, runtime config, GPU-util accounting, HWRT/freelist state, and compatibility/versioning data.
- Important symbols: `struct rogue_fwif_sysdata`, `rogue_fwif_osdata`, `rogue_fwif_fwcommoncontext`, `rogue_fwif_kccb_cmd`, `rogue_fwif_fwccb_cmd`, `rogue_fwif_compchecks`, `rogue_fwif_sysinit`, `rogue_fwif_runtime_cfg`, `rogue_fwif_hwrtdata`, plus large enum/bitfield sets for HWR state, init flags, power requests, cleanup types, and command opcodes. `ROGUE_CMD_MAGIC_DWORD` is the corruption/forward-compat marker embedded into command IDs.
- Dependencies/integration: includes `pvr_rogue_defs.h`, `pvr_rogue_fwif_common.h`, and `pvr_rogue_fwif_shared.h`; ends by including `pvr_rogue_fwif_check.h`, so layout assertions are coupled directly to the ABI definitions. This is the central contract between kernel driver and FW.
- Integration role: bridges submission (`kCCB`, `fwCCB`, client CCB headers), diagnostics (trace/HWR/fault info), power/DVFS control, render/compute context bookkeeping, and runtime telemetry into shared memory layouts the FW consumes directly.
- Risks/study notes: structure packing/alignment is critical, especially flexible-array and `aligned_u64` usage; many fields are explicitly “Compatibility and other flags,” implying extension points that must preserve offsets. Several comments describe runtime-sized trailing data or firmware build-option conditionals, so any edit here must be cross-checked against the companion offset-check header and actual FW implementation expectations.
