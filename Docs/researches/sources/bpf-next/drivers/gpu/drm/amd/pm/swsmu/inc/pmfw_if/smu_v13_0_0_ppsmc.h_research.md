# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_0_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_0_ppsmc.h`
- Purpose: dGPU-style SMU v13.0.0 PPSMC protocol with both runtime and debug-SMC message namespaces.
- Important symbols/config: standard feature-mask and table-transfer commands; BACO/D3 control; DPM controls; STB-to-DRAM logging; GFX DCS allow/disallow; UMSCH power control; memory retirement flags; IH host interrupt allow; `DEBUGSMC_MSG_*` secondary namespace.
- Dependencies: intended to work with table-layout headers like the large v13 driver-if files, though not included here.
- Integration role: control-plane ABI for modern RDNA-style PMFW including debugging/log dump flows and memory-retirement management.
- Risks: two command namespaces (`PPSMC_MSG_*` and `DEBUGSMC_MSG_*`) coexist; consumers must send them to the correct mailbox path. There are skipped IDs and late-added IDs up to `0x51`.
- Study notes: this file is a good baseline for later v13.0.7/v14.0.2 message evolution because the structure is already close.
