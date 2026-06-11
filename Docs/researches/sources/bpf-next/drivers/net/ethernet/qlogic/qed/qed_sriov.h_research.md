# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_sriov.h

Source group: `group-002622-0175b7612983`
Grouped report: `Docs/researches/groups/group-002622-0175b7612983_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_sriov.h`
- Purpose: SR-IOV public/private interface header for the `qed` driver. It defines PF/VF detection macros, VF and PF SR-IOV state structures, mailbox/bulletin abstractions, queue bookkeeping, workqueue flags, and the exported SR-IOV API surface.
- Important symbols: feature macros `IS_VF`, `IS_PF`, `IS_PF_SRIOV`, `IS_PF_SRIOV_ALLOC`; resource limits like `QED_MAX_VF_CHAINS_PER_PF`, `QED_ETH_VF_NUM_MAC_FILTERS`, and `QED_ETH_VF_NUM_VLAN_FILTERS`; per-VF state containers `struct qed_public_vf_info`, `struct qed_iov_vf_mbx`, `struct qed_vf_queue`, `struct qed_vf_shadow_config`, and `struct qed_vf_info`; PF-global state `struct qed_pf_iov` and `struct qed_hw_sriov_info`.
- Configuration relevance: `CONFIG_QED_SRIOV` gates the whole subsystem. In the disabled case, this header supplies stubbed inline no-op helpers so callers can stay unconditional at compile time.
- Dependencies: includes `qed_vf.h` for mailbox TLV/bulletin types and depends on many constants/types defined in the broader driver/HSI headers through those structures and prototypes.
- Integration role: the header is the shared schema for `qed_sriov.c` and other driver components that need VF iteration, bulletin/FLR/workqueue hooks, or access to VF-facing configuration state. The `qed_for_each_vf` macro centralizes active-VF traversal on top of `qed_iov_get_next_active_vf()`.
- Risks: several structs are long-lived state bags with cross-file invariants. `qed_vf_info` mixes mailbox transport, hardware identity, queue/SB allocation, live policy, and shadow config, so partial initialization or stale flags can have wide effects. The stubbed non-SR-IOV inline API makes build-time behavior clear, but also means callers must not rely on side effects when `CONFIG_QED_SRIOV` is off.
- Study notes: read this header before `qed_sriov.c`; it provides the vocabulary for mailbox flow, VF resource accounting, and the distinction between bulletin-enforced policy (`forced_*`, valid bits) and PF shadow/admin state (`p_vf_info`, `shadow_config`).
