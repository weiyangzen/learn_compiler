# Research: sources/bpf-next/drivers/scsi/fnic/fip.h

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fip.h`
Declares FIP state, VLAN bookkeeping, packed FIP frame layouts, constants, and public FIP function prototypes.

- Purpose: local schema and interface header for FNIC’s FIP control path.
- Important symbols: timeout/retry constants (`FCOE_CTLR_FIPVLAN_TOV`, `FCOE_CTLR_FCS_TOV`, `FCOE_CTLR_MAX_SOL`), descriptor-list lengths (`FIP_DISC_SOL_LEN`, `FIP_FLOGI_LEN`), enums `fdls_vlan_state` and `fdls_fip_state`.
- Structs: `fcoe_vlan` list entries plus packed FIP message wrappers such as `fip_vlan_req`, `fip_flogi`, `fip_flogi_rsp`, `fip_discovery`, `fip_disc_adv`, and keep-alive/CVL messages.
- Dependencies: `fdls_fc.h`, `fnic_fdls.h`, and kernel `fc_fip.h`.
- Integration role: shared contract between `fip.c` and the rest of FNIC for composing/parsing FIP Ethernet frames and tracking FIP discovery progress.
- Risks: packed message structs must stay aligned with FIP descriptor sizes declared in constants; any mismatch would break wire parsing.
- Study notes: the debug dump helper is conditionally compiled and useful when tracing FIP op/subcode traffic.
