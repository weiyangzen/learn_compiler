# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dalsmc.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dalsmc.h`
- Purpose: message-ID and response-code header for the DCN4.01 DAL-to-SMU protocol.
- Important symbols/configuration:
  - `DALSMC_VERSION 0x1`.
  - `DALSMC_Result_*` response constants.
  - `DALSMC_MSG_*` IDs for version checks, table transfers, hard-min/max programming, DPM queries, display count, P-state control, CAB, DRR indication, active/idle/SubVP hardmins, UMC-channel query.
  - `FclkSwitchAllow_e`.
- Dependencies: none in this file.
- Integration role: authoritative message-number table used by the DCN401 SMU message transport.
- Risks: this is protocol ABI, so any mismatch with PMFW breaks command dispatch silently at runtime.
- Study notes: compared with DCN35/DCN42, DCN401 exposes a richer DALSMC interface for DPM introspection and separate active/idle/SubVP hardmins.
