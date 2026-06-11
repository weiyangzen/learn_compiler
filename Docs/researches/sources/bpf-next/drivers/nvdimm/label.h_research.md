# Research: sources/bpf-next/drivers/nvdimm/label.h

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/label.h`
- Defines namespace label/index on-media ABI for EFI-style NVDIMM labels and CXL labels, plus constants and helper declarations used by label management code.
- Important ABI structures are `struct nd_namespace_index`, `struct nvdimm_efi_label`, `struct nvdimm_cxl_label`, and the `NVDIMM_{BTT,BTT2,PFN,DAX}_GUID` constants. Constants like `NSINDEX_ALIGN`, `NSLABEL_FLAG_UPDATING`, and `ND_LABEL_MIN_SIZE` are layout-sensitive.
- Integration role is as the schema contract between DIMM config storage and higher-level provisioning code. Study notes: the comments clearly distinguish region-vs-namespace CXL labels and the index free-bitmap format; any field additions must preserve the conditional-access rules used in `efi_namespace_label_has()`.
