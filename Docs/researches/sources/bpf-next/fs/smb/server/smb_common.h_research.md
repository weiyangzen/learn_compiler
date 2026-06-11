# Research: sources/bpf-next/fs/smb/server/smb_common.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/smb_common.h`
- Purpose: common ksmbd SMB protocol definitions and cross-module interfaces.
- Important symbols/configuration: protocol enum values `SMB1_PROT`..`SMB311_PROT`; generic access flag expansions like `GENERIC_READ_FLAGS`; SMB1 negotiate/header constants; packed response/data structs such as `smb_negotiate_rsp`, `file_names_info`, `file_id_both_directory_info`; vtable types `smb_version_ops` and `smb_version_cmds`.
- Dependencies: imports shared SMB wire headers from `../common/*`, server-local `smb2pdu.h`, and kernel types.
- Integration role: the main header tying negotiate/version dispatch, access-mask handling, directory info packing, and helper APIs together across server modules.
- Risks: mixes protocol constants, wire layouts, and behavior contracts in one header; several callbacks in `smb_version_ops` are optional depending on negotiated version, so callers must know which are valid.
- Study notes: this is the quickest map for what `smb_common.c` exports and how SMB1/2 server backends plug into `conn->ops`/`conn->cmds`.
