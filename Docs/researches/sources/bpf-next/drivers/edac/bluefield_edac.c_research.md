# Research: sources/bpf-next/drivers/edac/bluefield_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/bluefield_edac.c`
- Purpose and integration: ACPI-based Mellanox/NVIDIA BlueField memory-controller EDAC driver; it creates one `edac_mc` instance per MSS/MC described by firmware and supports either direct MMIO access or secure register access through Arm SMC calls.
- Important symbols and dependencies: EMI register definitions (`MLXBF_ECC_CNT`, `MLXBF_SYNDROM`, `MLXBF_ADD_INFO`, error address registers), SMC IDs for secure register access and DIMM discovery, and `struct bluefield_edac_priv`; `bluefield_edac_init_dimms()` queries firmware with `MLXBF_SIP_GET_DIMM_INFO` to populate size/type/package width/ranks; `bluefield_edac_check()` polls ECC counters and `bluefield_gather_report_ecc()` latches and reports the detailed address/syndrome through `edac_mc_handle_error()`. Depends on ACPI device properties (`mss_number`, `dimm_per_mc`, optional `sec_reg_block`) and `arm_smccc`.
- Risks and study notes: secure access failure paths collapse to `-1`, so callers only know “read/write failed”; DIMM selection for a reported rank uses a simple heuristic around `err_prank` and `dimm_ranks[0]`; if the latched syndrome type does not match the requested CE/UE class, the driver falls back to count-only reporting without location detail.
