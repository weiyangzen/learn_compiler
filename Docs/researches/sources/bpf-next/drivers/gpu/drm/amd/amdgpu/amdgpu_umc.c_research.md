# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.c

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.c`
- Purpose: UMC RAS/error-handling implementation for ECC poison, page retirement, address translation, and per-channel iteration.
- Important symbols: `amdgpu_umc_page_retirement_mca()` translates an MCA error address into retired-page records and persists bad pages; `amdgpu_umc_handle_bad_pages()` is the main bad-page ingestion path using direct query, firmware query, or SMU EEPROM records; `amdgpu_umc_pasid_poison_handler()` selects reset/retirement flow by platform generation and virtualization state; `amdgpu_umc_loop_channels()` abstracts iteration across node/UMC/channel topology.
- Dependencies: AMDGPU RAS manager, EEPROM control, SMU/DPM ECC queries, PSP address translation, KFD poison/ECC hooks, and UMC-IP-version-specific helpers such as `umc_v6_7_convert_error_address()`.
- Integration role: connects hardware ECC/poison reporting to the generic AMDGPU RAS framework, bad-page persistence, GPU reset policy, and KFD notification. It is the UMC-side policy layer above per-generation register/address-decoding code.
- Risks: behavior is heavily gated by platform mode (`xgmi.connected_to_cpu`, APU, SR-IOV, uniras, firmware vs direct query). Error-address storage is bounded by `max_ras_err_cnt_per_query`, so truncation handling matters. The function currently allocates `err_data->err_addr` before `page_retirement_lock` and may allocate it again in some query branches without freeing the first buffer first, which is worth auditing.
- Study notes: separate the concerns: address translation (`*_convert_error_address`, `amdgpu_umc_mca_to_addr`, `amdgpu_umc_pa2mca`), page retirement, and interrupt/reset dispatch. The topology helpers and `active_mask` logic are key for multi-node/AID parts.
