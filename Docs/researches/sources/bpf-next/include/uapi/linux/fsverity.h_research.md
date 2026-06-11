# Research: sources/bpf-next/include/uapi/linux/fsverity.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fsverity.h`
- Purpose: fs-verity userspace API for enabling verity, measuring digests, and reading verity metadata.
- Important symbols: hash algorithm IDs, `fsverity_enable_arg`, `fsverity_digest`, `fsverity_descriptor`, `fsverity_formatted_digest`, metadata type IDs, `fsverity_read_metadata_arg`, and `FS_IOC_ENABLE_VERITY`/`MEASURE_VERITY`/`READ_VERITY_METADATA`.
- Dependencies/integration/risk: variable-length structs and reserved fields are ABI-critical. Study note: comments distinguish between enable-time API and descriptor/digest formats needed by signing or external verification tools.
