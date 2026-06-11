# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/Makefile

Source group: `group-002613-762b1abe13f1`
Grouped report: `Docs/researches/groups/group-002613-762b1abe13f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/Makefile`
- Purpose: Kbuild manifest for the `qed` driver object.
- Important symbols/configuration:
  - Base object list under `qed-y` builds the common NIC core.
  - Feature-gated additions: `CONFIG_QED_FCOE`, `CONFIG_QED_ISCSI`, `CONFIG_QED_LL2`, `CONFIG_QED_OOO`, `CONFIG_QED_NVMETCP`, `CONFIG_QED_RDMA`, `CONFIG_QED_SRIOV`.
- Dependencies: Linux Kbuild config symbols decide which protocol/offload components are linked into `qed.o`.
- Integration role: documents the driver’s modular decomposition and compile-time feature matrix.
- Risks:
  - Feature combinations change object composition substantially; ABI/behavior depends on kernel config.
  - `qed.h` structures contain many `#ifdef CONFIG_QED_*` fields that must match these build selections.
- Study notes: use this file to understand subsystem boundaries before reading sources; it shows `qed_chain.c` is a common core utility, while RDMA/SR-IOV/NVMeTCP are optional layers.
