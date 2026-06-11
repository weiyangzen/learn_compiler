# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.c

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.c`
- Purpose: PF-side SR-IOV management and VF control plane, including enabling/disabling SR-IOV, mailbox request handling, VF reset/reconfiguration, per-VF MAC/VLAN/link/bandwidth/spoofing controls, multicast programming, and MDD handling.
- Important symbols: SR-IOV bring-up `__ixgbe_enable_sriov`, `ixgbe_enable_sriov`, `ixgbe_disable_sriov`, `ixgbe_pci_sriov_configure`; mailbox processing `ixgbe_msg_task`, `ixgbe_rcv_msg_from_vf`, `ixgbe_vf_reset_msg`; VF config handlers `ixgbe_set_vf_{mac,vlan,lpe,macvlan}`, `ixgbe_get_vf_{queues,reta,rss_key,link_state}`, `ixgbe_update_vf_xcast_mode`, `ixgbe_negotiate_vf_api`, `ixgbe_negotiate_vf_features`; ndo entry points `ixgbe_ndo_set_vf_*`; rate limiting via `ixgbe_set_vf_rate_limit`.
- Dependencies/config: gated in part by `CONFIG_PCI_IOV`; depends on mailbox protocol from `ixgbe_mbx.h`, PF mailbox implementation, many ixgbe MAC ops (`set_vfta`, anti-spoofing, MDD hooks), PCI SR-IOV helpers, netdev APIs, and queue-pool geometry derived from `ring_feature[RING_F_VMDQ]`.
- Integration role: this is the policy layer above mailbox transport. It interprets VF requests, enforces PF-admin policy/trust, mutates hardware filter state, and wires into PCI SR-IOV configuration callbacks and ndo operations.
- Risks: state is spread across hardware registers and `vfinfo[]`; ordering bugs around reset/mailbox/queue re-enable are possible; many policy failures respond with NACK but keep the VF alive; bandwidth and jumbo-frame logic are device-specific and restrictive; `ixgbe_msg_task` processes all VFs under `vfs_lock`, so slow mailbox handling can serialize control-plane work.
- Study notes: study this in three slices: SR-IOV lifecycle, mailbox protocol dispatch, and admin ndo controls. The mailbox command switch directly reflects constants in `ixgbe_mbx.h`.
