# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.c

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.c`
- Purpose: SR-IOV control plane for the `bnxt` PF/VF path. It implements VF ndo operations, VF resource reservation/freeing through HWRM, VF request forwarding/validation, VF representor interaction, and VF-side MAC synchronization.
- Important symbols: `bnxt_set_vf_mac()`, `bnxt_set_vf_vlan()`, `bnxt_set_vf_bw()`, `bnxt_set_vf_spoofchk()`, `bnxt_set_vf_trust()`, `bnxt_set_vf_link_state()`, `bnxt_get_vf_config()`, `bnxt_sriov_configure()`, `bnxt_cfg_hw_sriov()`, `bnxt_hwrm_exec_fwd_req()`, `bnxt_approve_mac()`, `bnxt_update_vf_mac()`.
- Configuration gates: almost all real logic is under `#ifdef CONFIG_BNXT_SRIOV`; the `#else` side provides stubs so callers can compile without SR-IOV support. Some behavior is also firmware-version/capability gated via `bp->hwrm_spec_code` and `bp->fw_cap`.
- Dependencies: Linux SR-IOV and netdevice ndo APIs, PCI SR-IOV helpers, HWRM request helpers from `bnxt_hwrm.h`, representor hooks from `bnxt_vfr.h`, and firmware ABI structs from `linux/bnxt/hsi.h`.
- Integration role: PF enable/disable flows allocate per-VF DMA request buffers, reserve firmware resources, optionally create switchdev VF representors, and later reclaim PF resources. On the VF side, `bnxt_update_vf_mac()` and `bnxt_approve_mac()` coordinate PF-approved admin MAC handling.
- Risks: cleanup paths are intricate and stateful (`active_vfs`, `hw_resc` consumption, DMA pages, representors); forwarded VF request validation is selective and many HWRM request types fall through unchanged; `bnxt_is_trusted_vf()` refreshes trust state via HWRM without checking the refresh result before reading cached flags.
- Study notes: the file mixes three concerns that are worth tracing separately: PF VF lifecycle, PF mediation of forwarded VF HWRM commands, and VF self-management. `bnxt_hwrm_func_vf_resc_cfg()` is the main resource-accounting routine.
