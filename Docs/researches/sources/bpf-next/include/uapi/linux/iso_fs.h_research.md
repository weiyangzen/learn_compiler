# Research: sources/bpf-next/include/uapi/linux/iso_fs.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/iso_fs.h`
Purpose: on-disk ISO9660/High Sierra filesystem layout definitions. Important symbols: `ISODCL`, volume descriptor structs, primary/supplementary/high-sierra descriptors, `iso_path_table`, `iso_directory_record`, and block-size constants. Dependencies/integration: includes `<linux/magic.h>` and fixed-width types; consumed by isofs parsers, image tools, and any code interpreting raw optical-media metadata. Risks/study notes: most fields are byte arrays containing multi-endian encoded numeric formats (`711/723/733` comments), so consumers must decode rather than cast; packed structs are ABI-critical.
