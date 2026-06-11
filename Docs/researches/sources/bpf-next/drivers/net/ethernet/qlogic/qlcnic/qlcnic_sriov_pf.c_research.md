# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_pf.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_pf.c`
- Purpose: PF-side SR-IOV policy and enforcement layer. It provisions per-VF vports/resources, validates or rewrites tunneled VF mailbox commands, handles FLR/soft-FLR, and exposes PF netdev ops for setting VF MAC/VLAN/rate/spoof-check.
- Important symbols: PF command handler tables `qlcnic_pf_bc_cmd_hdlr`, `qlcnic_pf_fw_cmd_hdlr`, passthrough command list `qlcnic_pf_passthru_supp_cmds`; provisioning helpers such as `qlcnic_sriov_pf_init()`, `qlcnic_pci_sriov_configure()`, `qlcnic_sriov_pf_cal_res_limit()`, `qlcnic_sriov_pf_config_vport()`, `qlcnic_sriov_pf_cfg_eswitch()`, and command validators for RX/TX ctx, MTU, RSS, interrupt coalescing, MAC/VLAN, link events.
- Dependencies: builds on the common back-channel machinery and core firmware mailbox APIs. It also depends on PF privilege checks/macros from `qlcnic.h` and standard netdev SR-IOV admin interfaces (`ndo_set_vf_mac`, `ndo_set_vf_vlan`, etc.).
- Integration role: central PF mediation point. VFs do not talk directly to privileged firmware operations; this file decides what gets passed through, what gets rewritten with PF-owned vport handles, and what is rejected.
- Risks: several code paths clear `vf->sriov_vlans` with `memset()` but do not reset `vf->num_vlan` (`set_vf_vlan`, channel term, FLR paths), so “any VLAN configured” state can become stale; many admin changes are only allowed while VF driver is down, so orchestration depends on correct `QLC_BC_VF_STATE` tracking; error reporting often returns generic `-EIO` after detailed validation failures, which can hide the real cause from callers.
- Study notes: command mediation is conservative and context-aware: PF injects vport handles into mailbox words, constrains MTU/coalescing/RSS to PF-provisioned limits, and manages the VF’s default MAC across guest VLAN transitions.
