# Research: sources/bpf-next/include/linux/soc/qcom/mdt_loader.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/mdt_loader.h`
- Purpose: Qualcomm MDT firmware image loading API.
- Important symbols: MDT type/reloc bits, `qcom_mdt_get_size()`, `qcom_mdt_load()`, `qcom_mdt_pas_load()`, `qcom_mdt_load_no_init()`, `qcom_mdt_read_metadata()`.
- Dependencies/integration: gated by `CONFIG_QCOM_MDT_LOADER`; integrates with generic firmware blobs, PAS/SCM contexts, device memory regions, and relocation-base reporting.
- Risks/study notes: callers must distinguish normal load, PAS-backed load, and “no init” load paths. Metadata-reading returns pointers or `ERR_PTR`, so error handling is pointer-encoded.
