# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_service.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_service.h`
- Purpose: Public PF service ABI management interface.
- Important symbols/config: Declares init, print, handshake, negotiated-version query, and reset helpers.
- Dependencies/integration/risk/study: This is the control surface used by handshake/relay code elsewhere. Study alongside `xe_sriov_pf_service_types.h` and the ABI constants header to understand what negotiated state actually gates.
