# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.h`
- Purpose: Southern Islands legacy DPM definition hub. It collects register IDs, default tuning constants, limits, enums, and the driver-side state structs used to build SMC tables and track runtime PM state.
- Important symbols/configuration: large blocks of `SI_*`/`SISLANDS_*` defaults encode power, thermal, clock, PCIe, ULV, CAC, and DTE tuning. `enum si_pcie_gen`, `struct rv7xx_pl`, `struct si_ps`, and the layered `rv7xx_power_info -> evergreen_power_info -> ni_power_info -> si_power_info` hierarchy are central.
- Dependencies: includes `amdgpu_atombios.h` for AtomBIOS voltage/state tables and `sislands_smc.h` for packed SMC-facing layouts and array sizes.
- Integration role: `struct si_power_info` is the top-level per-device container tying together clock register snapshots, MC register tables, leakage/voltage data, SMC SRAM offsets, powertune/DTE configuration, and scratch copies of firmware tables.
- Risks: many structs rely on positional embedding comments like “must be first!”, so layout changes would break code that upcasts or assumes common prefixes. Hardcoded defaults and magic register values are ASIC-specific and fragile. The `SI_TEMP_RANGE_*` comment suggests uncertainty in thermal bounds.
- Study notes: read this together with `sislands_smc.h` to separate host-side policy/state from packed firmware ABI. The MC/CAC/DTE substructures show what firmware tables the driver must populate before messaging the SMC.
