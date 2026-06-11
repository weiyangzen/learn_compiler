# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sriov.h

Source group: `group-002411-2aa8a6ad47b0`
Grouped report: `Docs/researches/groups/group-002411-2aa8a6ad47b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sriov.h`

- Purpose: SR-IOV public header for both PF and VF codepaths. It defines VF/VFQ/VFDB data models, resource counters, mailbox DMA containers, queue/SP backing storage, helper macros, and the compile-time SR-IOV API surface.
- Important symbols/configuration: `struct bnx2x_virtf` is the core VF state record; `struct bnx2x_vf_queue` wraps per-queue SP/filter objects; `struct bnx2x_vfdb` owns all PF-side SR-IOV state; `BNX2X_NR_VIRTFN()`, `for_each_vf`, `for_each_vfq`, `vf_igu_sb()`, `vfq_cl_id()`, `vfq_stat_id()` encode indexing rules; `VF_CFG_*`, `VF_*` and `BNX2X_VF_MAX_*` constants shape feature and resource policy.
- Dependencies: includes `bnx2x_vfpf.h` for mailbox TLVs and `bnx2x.h` for the core driver types. Many inline helpers assume surrounding register/CID layout defined elsewhere.
- Integration role: this header is the contract between PF SR-IOV implementation, VF mailbox code, and stats code. The `#ifdef CONFIG_BNX2X_SRIOV` split also makes SR-IOV a compile-time feature with stubbed no-op fallbacks.
- Risks: macros like `bnx2x_vfq(vf, nr, var)` and `BP_VF(bp, idx)` assume valid allocation and indexing, so callers must honor `vf_op_prep()`-style checks; `struct bnx2x_vf_bar_info` exists but visible code mostly uses raw `bars[]`; duplicated declaration of `bnx2x_sample_bulletin()` is harmless but noisy.
- Study notes: read this before the `.c` files. It explains how queue IDs, status blocks, bulletin boards, DMA regions, and CID windows are laid out, which is necessary to follow the PF/VF message handlers and stats query extension.
