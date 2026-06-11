# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_6_0_d.h

Source group: `group-001540-1243e0089803`
Grouped report: `Docs/researches/groups/group-001540-1243e0089803_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_6_0_d.h`
Purpose: pure register-address header for AMD SMU 6.0-era power/clock/thermal/GPIO/SMC blocks. It exposes only `#define` constants, so its value is as a hardware ABI map rather than executable logic.

Important symbols/configuration: register families are grouped by subsystem: `ixLCAC_MC[0-5]_*` for CAC controls, `mmCG_SPLL_*` and `mmSPLL_CNTL_MODE` for clock/PLL programming, `mmCG_THERMAL_*` and `ixTHM_TMON*_*` for thermal telemetry, `mmGPIOPAD_*` for GPIO control/interrupt state, and `mmSMC_*` plus `ixSMC_PC_C` for SMC indirect access/message passing. Naming distinguishes address spaces/prefixes: `mm*` look like MMIO register offsets, `ix*` look like indexed/indirect register addresses.

Dependencies and integration role: this header is designed to be paired with bitfield-mask headers such as `smu_6_0_sh_mask.h`; drivers need both address and field definitions to read/modify/write registers safely. It is consumed by low-level DRM/AMDGPU power-management code and any tooling that needs exact symbolic register names for firmware/SMC interaction.

Risks: there is no type safety or semantic validation; wrong pairing with another ASIC generation or wrong address-space accessor would silently hit the wrong hardware register. Alias-style duplicates such as `mmSMC_IND_DATA`/`mmSMC_IND_DATA_0` and `mmSMC_IND_INDEX`/`mmSMC_IND_INDEX_0` increase accidental misuse risk if code assumes they are distinct registers.

Study notes: treat this file as the address catalog, not the behavior spec. When tracing a register sequence, first identify the subsystem family, then cross-reference the matching `_sh_mask.h` entry for field layout.
