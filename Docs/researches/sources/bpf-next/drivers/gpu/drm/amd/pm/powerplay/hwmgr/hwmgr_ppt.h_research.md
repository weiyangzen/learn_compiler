# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr_ppt.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr_ppt.h`
- Purpose: PowerPlay table record definitions for clock/voltage, multimedia clocks, PCIe, and GPIO metadata.
- Important symbols/configuration: variable-length table structs such as `phm_ppt_v1_clock_voltage_dependency_table`, `phm_ppt_v1_mm_clock_voltage_dependency_table`, `phm_ppt_v1_voltage_lookup_table`, and `phm_ppt_v1_pcie_table`. Individual record types carry voltages, offsets, phases, CKS flags, and PCIe link parameters.
- Dependencies: includes `hardwaremanager.h`, `smumgr.h`, and `atom-types.h`.
- Integration role: backend PPT parsing code can use these definitions to materialize BIOS/firmware power tables into typed host-side data.
- Risks: flexible-array layouts require correct allocation sizing and count validation by callers. Several records mix indexed and absolute voltage fields, so parser logic must keep interpretation consistent.
- Study notes: this header is data-model oriented rather than executable logic. Pair it with PPT parser sources to see how AtomBIOS tables are translated into these runtime forms.
