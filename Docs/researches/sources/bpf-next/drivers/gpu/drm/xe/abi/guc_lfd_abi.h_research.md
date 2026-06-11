# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_lfd_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_lfd_abi.h`
Defines the GuC Log File Descriptor stream/file format introduced for exported log artifacts. Key elements are format version constants, typed LFD ranges in `enum guc_lfd_type`, OS IDs, generic block header `struct guc_lfd_data`, specialized payload structs, and `struct guc_lfd_file_header`; it depends on `guc_lic_abi.h` for overlapping log metadata vocabulary. Integration role is offline/on-disk log serialization rather than live MMIO/CTB messaging; risks are packed flexible-array parsing and needing to validate type ranges, `data_count`, and version fields before consuming blobs.
