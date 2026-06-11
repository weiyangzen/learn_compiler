# Research: sources/bpf-next/fs/vboxsf/shfl_hostintf.h

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/shfl_hostintf.h`
Purpose: shared ABI/header for the VirtualBox Shared Folders host-guest protocol, defining request IDs, flags, packed structs, and HGCM parameter layouts.

- Important symbols: operation numbers `SHFL_FN_*`; sentinel handles `SHFL_ROOT_NIL` and `SHFL_HANDLE_NIL`; packed protocol structs such as `shfl_string`, `shfl_fsobjattr`, `shfl_fsobjinfo`, `shfl_createparms`, `shfl_dirinfo`, `shfl_volinfo`, and per-call parameter blocks like `shfl_create`, `shfl_read`, `shfl_information`, `shfl_rename`, etc.
- Configuration/ABI details: many structures are `__packed` with `VMMDEV_ASSERT_SIZE()` checks, so layout stability is critical. Mode bits mirror Unix concepts with `SHFL_UNIX_*` and `SHFL_TYPE_*`. `SHFL_MAX_RW_COUNT`, `SHFL_MAX_LEN`, and `SHFL_MAX_MAPPINGS` are protocol limits.
- Dependencies: depends on `linux/vbox_vmmdev_types.h` for HGCM parameter definitions and size assertions.
- Integration role: this is the binary contract used by `vboxsf_wrappers.c` and interpreted by higher-level filesystem code. It is the most ABI-sensitive file in the `vboxsf` subset.
- Risks: any layout drift breaks host/guest interoperability. The protocol mixes pointers, value32/value64, packed unions, and variable-length strings, so callers must size buffers exactly and respect endian/layout assumptions.
- Study notes: read this before the wrappers; it explains why upper layers manually populate `vmmdev_hgcm_function_parameter` fields and why many operations treat “success with NIL handle/result code” as a meaningful outcome.
