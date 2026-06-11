# Research: sources/bpf-next/fs/smb/common/cifs_md4.c

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/common/cifs_md4.c`
- Purpose: standalone MD4 implementation exported for SMB-related consumers.
- Important symbols/configuration: core round helpers `F/G/H`, `ROUND1/2/3`, block transform `md4_transform()`, context/block endian adapter `md4_transform_helper()`, public API `cifs_md4_init`, `cifs_md4_update`, `cifs_md4_final`, and `EXPORT_SYMBOL_GPL` on all three entry points.
- Dependencies: `md4.h`, kernel endian conversion helpers (`le32_to_cpu_array`, `cpu_to_le32_array`), module metadata, and standard kernel memory/string APIs.
- Integration role: supplies legacy MD4 hashing for SMBFS/CIFS authentication or protocol compatibility code that cannot use a generic crypto transform directly.
- Risks: MD4 is cryptographically obsolete; this is strictly compatibility code. Endianness handling is subtle but intentional: block data copied from the wire/string stream is converted from little-endian before transform, while the final length words are written in host form and only the first 14 words are converted before the last transform.
- Study notes: `byte_count` is tracked in bytes, padding is added in `final`, and the state is zeroed after digest emission.
