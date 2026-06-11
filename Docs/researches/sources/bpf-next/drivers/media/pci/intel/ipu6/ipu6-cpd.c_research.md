# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-cpd.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-cpd.c`
- Purpose: validates IPU6 CPD firmware containers and builds the package-directory blob consumed by secure firmware/authentication flows.
- Important symbols: `ipu6_cpd_get_entry()`/`*_manifest`/`*_metadata`/`*_moduledata` index CPD sections; metadata helpers read component IDs/versions; `ipu6_cpd_parse_module_data()` converts module-data entries into `_IUPKDR_` package-directory entries; `ipu6_cpd_validate_*()` checks CPD, metadata, and moduledata bounds/markers.
- Dependencies: CPD structure definitions, DMA alloc/sync helpers, and bus-device firmware SG state.
- Integration role: bridges raw firmware image layout to the package-directory DMA buffer later referenced by buttress authentication.
- Risks: extensive trust in packed on-disk structures; size arithmetic and offsets must remain exact; component count/version limits are enforced but only for visible metadata layout.
- Study notes: the package directory reserves space for 16 entries total and then appends manifest + metadata; validation order is CPD header → metadata → moduledata.
