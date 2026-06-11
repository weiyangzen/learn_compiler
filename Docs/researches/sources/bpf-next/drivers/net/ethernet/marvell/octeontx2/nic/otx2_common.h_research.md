# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.h

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.h`
- Central shared header for the OcteonTX2/CN10K/CN20K NIC driver stack; defines device IDs, capability bits, mailbox wrappers, register access helpers, queue/flow/PTP/QoS/MACsec state, and the main `struct otx2_nic`.
- Important symbols: `struct otx2_hw`, `struct otx2_nic`, `struct otx2_flow_config`, `struct otx2_ptp`, `struct dev_hw_ops`; flag namespaces in `cap_flag` and `flags`; inline platform probes like `is_dev_otx2()`, `is_dev_cn10kb()`, `is_cn20k`-style helpers.
- Dependencies are broad and intentional: Linux netdev/ethtool/PTP/devlink/DCB/MACsec APIs, RVU/NPC/mbox interfaces, QoS/rep/IPsec/CN20K-specific headers. This header is the contract tying all later `.c` files together.
- Integration role: hides block-address remapping in `otx2_get_regaddr()`, normalizes mailbox send/wait helpers, abstracts CN10K/CN20K free/alloc pointer operations, and publishes most cross-file entry points.
- Risks: very high coupling; bit positions in `cap_flag`/`flags` are ABI-like internal contracts and must stay synchronized across all translation units. `otx2_atomic64_add()` is only real on `CONFIG_ARM64`; non-ARM64 fallback returns `0`, so callers implicitly assume supported architecture. Many inline mailbox helpers may sleep and are unsafe in atomic contexts unless the busy-poll variant is used.
- Study notes: `otx2_setup_dev_hw_settings()` is the main per-silicon capability gate; `otx2_get_smq_idx()` shows how base TX, PFC, and QoS queues resolve to scheduler queues; `MBOX_MESSAGES` macro expansion generates typed mailbox allocators.
