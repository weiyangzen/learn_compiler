# Research: sources/bpf-next/drivers/scsi/bfa/bfa_defs_fcs.h

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_defs_fcs.h`
- Purpose: FCS-layer schema header defining fabric/VF, local-port, virtual-port, remote-port, and ITNIM state/attribute/stat structures.
- Important symbols/config: `enum bfa_vf_state`, `enum bfa_lport_state`, `enum bfa_vport_state`, `enum bfa_rport_state`, and `enum bfa_itnim_state` define the major control-plane state spaces; `struct bfa_lport_cfg_s`, `struct bfa_lport_attr_s`, `struct bfa_rport_attr_s`, `struct bfa_vport_attr_s`, and stats structs are the main data carriers.
- Dependencies: builds on FC protocol/base types from `bfa_fc.h` and service-layer types from `bfa_defs_svc.h`.
- Integration role: provides the typed contract between lower HAL services and higher Fibre Channel services logic for discovery, NPIV/vports, remote-port tracking, and initiator-target nexus state.
- Risks: several state enums are API-visible and must stay stable; `BFA_FCS_VPORT_CREATED` and `BFA_FCS_VPORT_OFFLINE` share value `1`, so consumers must treat them as aliases, not distinct states; many stats structs are large and semantically version-sensitive.
- Study notes: focus first on `bfa_lport_cfg_s`/`bfa_lport_attr_s` and `bfa_rport_attr_s`; those explain what higher FCS code will need from login/discovery paths.
