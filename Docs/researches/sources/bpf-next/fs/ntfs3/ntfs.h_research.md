# Research: sources/bpf-next/fs/ntfs3/ntfs.h

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/ntfs.h`
- Purpose: core NTFS on-disk ABI header. It defines boot sector, MFT record, attribute, index, security, reparse-point, EA, ACL/SID, and other wire-format structs plus small access/validation helpers.
- Important symbols/configuration: `CLST` switches between `u32`/`u64` under `CONFIG_NTFS3_64BIT_CLUSTER`; `NTFS3_CHECK_FREE_CLST` enables extra run/bitmap validation; many `enum` values are stored as little-endian constants (`ATTR_TYPE`, `FILE_ATTRIBUTE`, `NTFS_SIGNATURE`, reparse tags); `MFTRECORD_FIXUP_OFFSET` controls whether newly formatted MFT records use the old or newer fixup layout.
- Dependencies/integration: consumed by all ntfs3 implementation files; relies on kernel endian helpers, `Add2Ptr`/`PtrOffset` style pointer math from shared headers, and `static_assert` to freeze binary layout.
- Risks and study notes: helpers often assume caller already validated bounds; several bit tests operate directly on little-endian fields; layout correctness is critical because many structs are variable-length and parsed by offset fields (`name_off`, `data_off`, `run_off`); `resident_data_ex`, `hdr_first_de`, `mi`-side helpers are the main safe-entry points worth tracing first.
