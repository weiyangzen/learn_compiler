# Research: sources/bpf-next/fs/smb/client/nterr.h

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/nterr.h`
- Purpose: NTSTATUS constant catalog and a small mapping struct used for NT-status to DOS-error translation.
- Important symbols/config: `struct ntstatus_to_dos_err` and a very large set of `NT_STATUS_*`/`NT_ERROR_*` macros, with comments encoding DOS mapping metadata.
- Dependencies: integer typedefs only; this is effectively protocol/constants data.
- Integration role: canonical error namespace for SMB protocol handling and any generated mapping tables such as the referenced `smb1_mapping_table.c`.
- Risks/study notes: comments are semantically significant because they describe mapping-table generation inputs; if constants change, downstream mapping generation can drift.
