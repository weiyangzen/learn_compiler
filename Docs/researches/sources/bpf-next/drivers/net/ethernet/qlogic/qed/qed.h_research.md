# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed.h

Source group: `group-002613-762b1abe13f1`
Grouped report: `Docs/researches/groups/group-002613-762b1abe13f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed.h`
- Purpose: central internal header for the `qed` driver, defining device/hwfn state, resource enums, tunnel/QM/DMAE metadata, feature flags, register-access macros, and common prototypes.
- Important symbols/configuration:
  - High-level topology/state: `struct qed_dev`, `struct qed_hwfn`, `struct qed_hw_info`.
  - Personalities and capabilities: `enum qed_pci_personality`, `enum qed_dev_cap`, personality helper macros (`QED_IS_RDMA_PERSONALITY`, etc.).
  - Resource accounting: `enum qed_resources`, `enum QED_FEATURE`, `resc_start/resc_num`, `feat_num`.
  - Interrupt/DMA/QM/tunnel support: `struct qed_int_params`, `struct qed_dmae_info`, `struct qed_qm_info`, `struct qed_tunnel_info`, `struct qed_tunn_*`.
  - BAR/register access helpers: `REG_RD/WR`, `DOORBELL`, `qed_db_addr()`, `qed_db_addr_vf()`.
  - Recovery/debug plumbing: `struct qed_db_recovery_info`, `dbg_features`, `slowpath_wq` fields, many recovery/helper prototypes.
- Dependencies: kernel core types plus local HSI/debug/MFW headers (`qed_hsi.h`, `qed_dbg_hsi.h`, `qed_mfw_hsi.h`, `qed_debug.h`) and exported Linux qed interface headers.
- Integration role: shared contract across virtually all `qed` compilation units. It defines the in-memory model of a QED device and the helper API surface used by subsystems.
- Risks:
  - Very large cross-module state structs; field changes have broad fallout.
  - Many macros assume exact HSI field layouts and BAR mappings.
  - Mixed conditional compilation (`CONFIG_QED_LL2`, `CONFIG_QED_SRIOV`) means structure layout and behavior vary by config.
- Study notes: start with `struct qed_dev` and `struct qed_hwfn`, then map enums/macros back to the Makefile feature list. `qed_chain.c` mainly depends on general device/DMA access from this header family, not the full protocol stack.
