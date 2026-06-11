# Research: sources/bpf-next/include/linux/adreno-smmu-priv.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/adreno-smmu-priv.h`
- Purpose: private contract between the Adreno GPU driver and the Adreno-specific SMMU integration layer.
- Important symbols/configuration: `struct adreno_smmu_fault_info` captures key fault registers; `struct adreno_smmu_priv` is a callback table for TTBR1 query, TTBR0 programming, fault extraction, stall control, translation resume, and optional PRR controls.
- Dependencies/integration: depends on `struct io_pgtable_cfg`, `phys_addr_t`, and shared coordination between DRM/MSM GPU code and SMMU code.
- Risks: this is explicitly private, layout-sensitive ABI between two in-kernel components; mis-synchronized callback semantics could break GPU context switching or fault recovery.
- Study notes: the comments explain why the split exists: the GPU directly touches the SMMU for context switches, so generic arm-smmu ownership is intentionally pierced.
