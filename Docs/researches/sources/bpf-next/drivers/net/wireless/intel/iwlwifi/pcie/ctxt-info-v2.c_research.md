# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/ctxt-info-v2.c

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/ctxt-info-v2.c`

- Purpose: builds and tears down the newer PCIe “context info v2” firmware self-load structures, including peripheral scratch/control blocks, debug destination setup, IML loading, and DRAM-backed PNVM/reduced-power payload provisioning.
- Important symbols: `iwl_pcie_ctxt_info_v2_alloc()` allocates and fills `iwl_context_info_v2`, `prph_scratch`, `prph_info`, firmware sections, and IML; `iwl_pcie_ctxt_info_dbg_enable()` programs early-debug destination flags; `iwl_pcie_ctxt_info_v2_kick()` writes CSR context/IML registers to start self-load; `iwl_trans_pcie_ctx_info_v2_load_pnvm()` and `_load_reduce_power()` stage optional payloads; `*_set_pnvm()` and `*_set_reduce_power()` publish staged DRAM addresses into scratch control fields.
- Configuration and dependencies: depends on device-family gating, `trans->conf` scratch flags, DMI approval for `SCU_FORCE_ACTIVE`, firmware INI debug allocation metadata, generic DMA/context-info helpers from the legacy context code, and PCIe register programming helpers.
- Integration role: this file is the firmware bootstrap ABI for newer hardware. It is also the handoff point for optional calibration/config data (PNVM, reduced-power tables) that firmware consumes during or after boot.
- Risks: allocation/teardown ownership spans multiple objects and later boot phases, so failure-path auditing matters. Payload loading supports both fragmented and contiguous firmware capability modes; the scratch descriptors must match firmware expectations exactly. The DMI-based `SCU_FORCE_ACTIVE` override is intentionally narrow and platform-sensitive.
- Study notes: compare this with `ctxt-info.c` to understand the transport evolution from legacy context info to scratch-based self-init. The debug path is especially important for bring-up because it changes firmware memory destinations before boot.
