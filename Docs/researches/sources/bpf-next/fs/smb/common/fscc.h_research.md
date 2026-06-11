# Research: sources/bpf-next/fs/smb/common/fscc.h

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/common/fscc.h`
- Purpose: declares packed wire-layout structs and constants for MS-FSCC filesystem control, reparse point, file info, filesystem info, and POSIX extension payloads.
- Important symbols/configuration: reparse buffers (`reparse_*` structs), duplicate extents structs, integrity/query region structs, `FILE_BASIC_INFO`, directory info structs, rename/link info with `__struct_group`, filesystem attribute/device/size structs, notify records, and many protocol flags such as `FILE_ATTRIBUTE_*`, `FS_*_INFORMATION`, `OWNER_SECINFO`, `DACL_SECINFO`.
- Dependencies: kernel fixed-width/endian types and helper macros like `DECLARE_FLEX_ARRAY`, `static_assert`, `offsetof`, `__struct_group`.
- Integration role: shared ABI header for any code serializing/deserializing SMB filesystem-class payloads. The comments tie most structs back to exact MS-FSCC sections, making this a protocol contract file.
- Risks: these are binary layouts, so packing, field widths, and endianness are critical. Several fields are explicitly documented as opaque endianness (`PersistentFileHandle`, `VolatileFileHandle`), which is easy to misuse if treated as normal integers.
- Study notes: the `static_assert` checks on rename/link headers are there to ensure new fields stay inside the grouped fixed header and do not silently break flex-array offsets.
