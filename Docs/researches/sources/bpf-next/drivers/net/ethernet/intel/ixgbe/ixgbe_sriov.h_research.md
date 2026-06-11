# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.h

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.h`
- Purpose: SR-IOV public header exposing VF-count limits, PF helper prototypes, ndo control hooks, and a small inline helper for writing per-VF VLAN insertion state.
- Important symbols: VF caps `IXGBE_MAX_VFS_DRV_LIMIT`, `IXGBE_MAX_VFS_{1TC,4TC,8TC}`; prototypes for mailbox/MDD/VF control functions; inline `ixgbe_set_vmvir`.
- Dependencies/config: `ixgbe_restore_vf_multicasts` and `ixgbe_enable_sriov` are conditionally declared with `CONFIG_PCI_IOV`; `ixgbe_set_vmvir` writes `IXGBE_VMVIR`.
- Integration role: shared interface between SR-IOV implementation and the wider driver. The inline helper encapsulates the register encoding for VLAN ID + QoS + enable bit.
- Risks: VF limits encode hardware/resource policy, not just PCI maximums; callers must still validate traffic-class and pool constraints in implementation.
- Study notes: use this as the concise index for SR-IOV entry points; most semantics live in `ixgbe_sriov.c`.
