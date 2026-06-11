# Research: sources/bpf-next/drivers/scsi/fnic/fip.c

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fip.c`
Implements FIP-assisted discovery for VLAN selection, FCF discovery, FIP FLOGI, keep-alives, CVL handling, and timer-driven restart paths.

- Purpose: handles the Ethernet/FIP phase that precedes or complements FDLS fabric discovery when `usefip` is enabled.
- Important symbols/configuration: `FIP_FNIC_RESET_WAIT_COUNT`; state transitions through `iport->fip.state`; timers `retry_fip_timer`, `fcs_ka_timer`, `enode_ka_timer`, `vn_ka_timer`.
- Main flows: `fnic_fcoe_send_vlan_req()` discovers VLANs, `fnic_fcoe_start_fcf_discovery()` solicits FCF advertisements, `fnic_fcoe_start_flogi()` sends encapsulated FLOGI, `fnic_fcoe_process_flogi_resp()` programs MAC/port ID and hands off to `fnic_fdls_disc_start()`.
- Frame processing: `fdls_fip_recv_frame()` demuxes FIP op/subcode pairs to VLAN response, discovery advertisement, CVL, or FLOGI response handling.
- Dependencies: `fnic.h`, `fip.h`, FDLS frame allocation and OXID helpers, Ethernet helpers, timers/workqueues, `vnic_dev_add_addr()/del_addr()`.
- Integration role: front-end discovery/control path for FCoE over Ethernet; it selects the FCF and bootstrap identity that FDLS later uses for FC login and target discovery.
- Risks: VLAN response parsing only keeps the first VLAN descriptor encountered because of the `break`; that may be intentional prioritization or a limitation. CVL handling waits on reset completion in a loop, so reset sequencing is important.
- Study notes: track `iport->fip.state` and the selected FCF fields (`fcf_mac`, priority, keep-alive period). FIP and FDLS share OXID/frame infrastructure but run different protocol phases.
