# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_sf.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_sf.h`
- Purpose: static firmware string-format catalog for trace/log decoding, plus the encoding scheme for string-format IDs.
- Important symbols: `enum rogue_fw_log_sfgroups`, `ROGUE_FW_LOG_CREATESFID`, `ROGUE_FW_LOG_VALIDID`, group/param extraction macros, and the very large `stid_fmts[]` table mapping IDs to printf-style messages across main/MTS/cleanup/CSW/BIF/PM/RPM/RTD/SPM/POW/HWR/HWP/DMA/DBG groups.
- Dependencies/integration: standalone except for standard types; this is host-side decode metadata for FW trace packets whose IDs embed group and parameter count.
- Risks/study notes: the file explicitly forbids rearranging or deleting entries because compatibility depends on stable IDs. The table is effectively part of the trace ABI; additions are safer than edits. It is also a useful behavioral index for understanding firmware subsystems and expected fault modes.
