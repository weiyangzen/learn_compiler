# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sriov.c

Source group: `group-002505-42d29453a316`
Grouped report: `Docs/researches/groups/group-002505-42d29453a316_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sriov.c`
- Purpose: implements SR-IOV VF lifecycle for the ICE PF, including VF creation/destruction, queue/MSI-X mapping, reset handling, event processing, and ndo/sysfs VF configuration.
- Important symbols/configuration:
  - VF table/resource lifecycle: `ice_create_vf_entries`, `ice_start_vfs`, `ice_free_vfs`, `ice_free_vf_entries`, `ice_free_vf_res`.
  - Mapping and register programming: `ice_ena_vf_msix_mappings`, `ice_ena_vf_q_mappings`, `ice_dis_vf_mappings`, `ice_calc_vf_reg_idx`.
  - SR-IOV enable path: `ice_set_per_vf_res`, `ice_ena_vfs`, `ice_pci_sriov_ena`, `ice_sriov_configure`.
  - Reset integration via `ice_sriov_vf_ops`: clear status/mailbox, trigger/poll reset, post-rebuild restore.
  - Dynamic VF resource change: `ice_sriov_set_msix_vec_count`, `ice_sriov_remap_vectors`.
  - VF admin operations: `ice_set_vf_mac`, `ice_set_vf_trust`, `ice_set_vf_spoofchk`, `ice_set_vf_link_state`, `ice_set_vf_port_vlan`, `ice_set_vf_bw`, `ice_get_vf_cfg`, `ice_get_vf_stats`.
  - Event/error handling: `ice_process_vflr_event`, `ice_vf_lan_overflow_event`, MDD print helpers, `ice_restore_all_vfs_msi_state`.
- Dependencies:
  - PCI SR-IOV core, MSI-X state, many ICE subsystems (`vf_lib`, `eswitch`, `virtchnl`, VLAN, DCB, flow, flex pipe), plus RCU, hash tables, krefs, mutexes, register accessors.
- Integration role:
  - This is the PF-side orchestrator for VF existence and policy. It connects kernel SR-IOV enablement, hardware register programming, VSI creation, and virtchnl-facing VF reset/config behavior.
  - Also provides the PF netdev ndo/sysfs handlers used by host administrators to manage per-VF MAC, trust, VLAN, link state, and bandwidth.
- Risks:
  - Concurrency is subtle: VF objects are protected by a mix of `table_lock`, per-VF `cfg_lock`, RCU traversal, and reference counting.
  - Rollback paths are complex, especially in `ice_start_vfs` and `ice_sriov_set_msix_vec_count`; partial rebuild or remap failure can leave state fragile.
  - Queue mapping only supports contiguous mode; scattered mode logs errors instead of implementing equivalent register programming.
  - Several user operations trigger VF reset as a side effect, which is correct but operationally disruptive.
  - Rate limiting validation depends on current link speed and DCB state; incorrect sequencing could reject otherwise valid settings.
- Study notes:
  - Best reading order: resource sizing (`ice_set_per_vf_res`) -> enable path (`ice_ena_vfs`) -> mapping helpers -> reset ops -> ndo/sysfs config handlers.
  - The core model is “PF owns VF objects and hardware resources; each config mutation either reprograms live VSI state or forces a VF reset so the guest re-discovers its contract.”
