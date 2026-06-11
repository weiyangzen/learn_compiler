# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_8.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_8.h`
- Purpose: focused SMU15.0.8 auxiliary ABI for I2C transactions, MCA bank dumping, AVFS debug tables, and thermal interrupt bit definitions.
- Important symbols/config: `SwI2cRequestExternal_t`; `MCA_BANK_OFFSET_e`; error code enums `ERR_CODE_e` and `GC_ERROR_CODE_e`; `AvfsDebugTableMid_t`, `AvfsDebugTableAid_t`, `AvfsDebugTableXcd_t`; IH interrupt constants and `ClearMcaOnRead_*` flags.
- Dependencies: expects external message definitions to use these payloads and offsets; reuses standard integer types only.
- Integration role: supplements the main driver interface with service/debug-oriented payloads for memory-controller error inspection and voltage/frequency characterization.
- Risks: comments describe 64-bit register access as paired 32-bit reads; callers must construct offsets exactly. Some enum aliases intentionally share values (`MP5_CODE_SMN_SLVERR = CODE_SMN_SLVERR`), so code should not assume separate namespaces.
- Study notes: this file is mostly operational tooling ABI, not policy tables. Start with the comment above `MCA_BANK_OFFSET_e`; it explains the intended host protocol.
