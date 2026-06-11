# Research: sources/bpf-next/fs/smb/client/smb1maperror.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1maperror.c`
- Purpose: maps SMB1 DOS/NT status errors into Linux errno values via generated lookup tables, with init-time sort validation and optional KUnit exports.
- Important symbols: `map_smb_to_linux_error`, `map_and_check_smb_error`, `search_ntstatus_to_dos_map`, `search_mapping_table_ERRDOS`, `search_mapping_table_ERRSRV`, `smb1_init_maperror`, `DEFINE_CHECK_SORT_FUNC`.
- Dependencies: generated include files `smb1_err_dos_map.c`, `smb1_err_srv_map.c`, `smb1_mapping_table.c`; SMB header flags; inline binary search helpers.
- Integration role: SMB1 receive path uses this as the protocol-specific error mapper; reconnect logic hooks on `ERRbaduid`.
- Risks: correctness depends entirely on generated tables staying sorted and complete; some NT status cases are handled specially outside the generic mapping path (`NOT_A_REPARSE_POINT`, `PRIVILEGE_NOT_HELD`).
- Study notes: the design is layered: NT status -> DOS class/code -> POSIX errno.
