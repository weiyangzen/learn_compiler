# Research: sources/bpf-next/fs/smb/client/smb1ops.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1ops.c`
- Purpose: SMB1/CIFS protocol backend implementation and registration via `smb1_operations` / `smb1_values`.
- Important symbols: `reset_cifs_unix_caps`, cancel helpers (`send_nt_cancel`, `send_lock_cancel`, `cifs_send_cancel`), negotiation sizing (`smb1_negotiate_wsize`, `smb1_negotiate_rsize`), metadata/query helpers (`cifs_query_path_info`, `cifs_query_file_info`, `cifs_get_srv_inum`), attribute setting `smb_set_file_info`, special-file creation `cifs_make_node`, protocol tables `smb1_operations`, `smb1_values`.
- Dependencies: nearly every SMB1 transport/proto helper, CIFS Unix extensions, reparse code, xattr support, DFS helpers, capability bits from `smb1pdu.h`.
- Integration role: central protocol vtable binding SMB1-specific implementations into the generic client core.
- Risks: very broad surface area; many fallbacks depend on server capability quirks (NT vs non-NT servers, Unicode wildcard behavior, Unix extensions, EA availability); `cifs_query_path_info` and `smb_set_file_info` contain especially intricate compatibility logic.
- Study notes: read this file as the SMB1 protocol adapter. The final `smb1_operations` initializer is the quickest index of what functionality SMB1 overrides.
