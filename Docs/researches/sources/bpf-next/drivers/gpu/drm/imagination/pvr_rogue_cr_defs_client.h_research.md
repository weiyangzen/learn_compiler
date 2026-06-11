# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_cr_defs_client.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_cr_defs_client.h`
- Purpose: client-facing register definition header for selected Rogue GPU control registers used by tiling, anti-aliasing, screen sizing, and macrotile setup.
- Important symbols: `ROGUE_CR_TE_AA` encodes MSAA mode bits (`Y2`, `Y`, `X`, `X2`) with detailed comments tying valid combinations to ISP samples-per-pixel; `ROGUE_CR_TE_MTILE1/2` define X/Y macrotile boundaries; `ROGUE_CR_TE_SCREEN`, `ROGUE_CR_PPP_SCREEN`, and `ROGUE_CR_ISP_MTILE_SIZE` define tile/pixel screen limits and macrotile size fields.
- Dependencies/integration: pure macro header, no includes; intended to be consumed by driver code that programs these GPU registers and by higher-level FW interface structs that carry corresponding register values.
- Risks/study notes: comments describe hardware-valid AA combinations, including unsupported XE cases; field macros are mixed style (`U`, `ull`, raw hex), so consumers must use correct register width and masking discipline.
