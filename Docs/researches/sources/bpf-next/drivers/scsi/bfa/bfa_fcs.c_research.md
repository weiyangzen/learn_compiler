# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcs.c

Source group: `group-003183-3d4a9df89213`
Grouped report: `Docs/researches/groups/group-003183-3d4a9df89213_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcs.c`
- Purpose: main FCS control plane for fabric/login lifecycle. It initializes the fabric object, handles link-up/down, FLOGI/N2N behavior, unsolicited frame routing, symbolic-name setup, PBC vport creation, and stop/delete orchestration.
- Important symbols/configuration: fabric retry and cleanup delays (`BFA_FCS_FABRIC_RETRY_DELAY`, `BFA_FCS_FABRIC_CLEANUP_DELAY`), the `bfa_fcs_fabric_set_opertype` macro for topology-derived port role, and the large `bfa_fcs_fabric_sm_*` state machine covering creation, link-down, FLOGI, auth, no-fabric, online, loopback, stop, and delete.
- Dependencies/integration: depends on lower BFA services (`bfa_fcport_*`, `bfa_lps_*`, `bfa_uf_*`, timers, wait counters), FC frame builders/parsers (`fcbuild_init`, `fc_flogi_acc_build`), and higher FCS modules such as lport/vport/rport. It also registers port-event and unsolicited-frame callbacks at attach time.
- Integration role: this file owns the base fabric object inside `struct bfa_fcs_s`; it brings logical ports online/offline, propagates events to vports, and routes incoming frames either to the fabric itself or to the correct lport/vport based on VF tagging and destination FCID. `bfa_fcpim` functionality depends on this layer making rports and lports transition correctly.
- Notable behavior: switched fabrics use FLOGI through LPS; direct-attached/loop paths move to `BFA_FCS_FABRIC_N2N` or loop online without full fabric login. Loopback detection is done by spotting the adapter’s own FLOGI echoed back. Symbolic-name builders compose adapter model, driver version, host name, and OS metadata.
- Risks/study notes: the file is also state-machine dense, and many operations complete asynchronously via timers/wait counters/callbacks. Frame routing correctness depends on VF header parsing and pid matching. Some states are intentionally sparse (`evfp_done`, `isolated`) and likely rely on behavior elsewhere, so treat them as coordination points rather than full implementations.
