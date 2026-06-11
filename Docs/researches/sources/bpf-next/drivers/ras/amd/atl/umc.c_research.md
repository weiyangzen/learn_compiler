# Research: sources/bpf-next/drivers/ras/amd/atl/umc.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/umc.c`
- Purpose: handles UMC-topology-specific pieces of address translation, especially MI300 DRAM-address-to-normalized-address reconstruction and row retirement.
- Important symbols: `get_umc_info_mi300()` reads static hashing/bit-placement registers; `convert_dram_to_norm_addr_mi300()` reverses bank/PC hashing and reconstructs the normalized address; `convert_umc_mca_addr_to_sys_addr()` is the top-level translator used by other RAS code.
- MI300-specific data is cached globally in `addr_hash` and `bit_shifts`, assuming all nodes/UMCs are identically programmed; `umc_coh_st_map[]` maps UMC instance IDs to coherent-station IDs.
- Dependencies: `internal.h`, SMN access via `amd_smn_read()`, topology helpers, PRM wrapper in `prm.c`, and the software translation fallback `norm_to_sys_addr()` declared elsewhere.
- Integration role: bridges x86 MCA error records (`struct atl_err`) to system physical addresses for both runtime translation and row retirement; `fmpm.c` consumes both `amd_convert_umc_mca_addr_to_sys_addr()` and `amd_retire_dram_row()`.
- Risks: MI300 logic assumes fixed hardware mappings and identical per-UMC programming; if those assumptions fail, the cached global decode becomes wrong system-wide. Error returns are again multiplexed through `unsigned long`.
- Study notes: focus on the address format comments and the two-stage flow: MCA/DRAM address to normalized address here, then normalized address to SPA via PRM or software ATL.
