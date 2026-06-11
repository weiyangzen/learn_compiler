# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/types.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/types.h`
- Purpose: shared protocol/type definitions for IEs and TLVs used by classic Libertas commands, scans, thresholds, LED config, and mesh config.
- Key symbols: IEEE IE structs, `mrvl_ie_header`, TLV type constants (`TLV_TYPE_*`), channel-scan structures, RSN/auth/power/threshold TLVs, and mesh IE/default structs.
- Dependencies/integration: included by `host.h`; its layouts feed directly into command payloads in the core, mesh, and transport layers.
- Risks/study notes: this is wire-format ABI; many structs use flexible-array members and `__packed`; TLV numeric IDs are firmware contract points, including the mesh split between `TLV_TYPE_MESH_ID` and `TLV_TYPE_OLD_MESH_ID`.
