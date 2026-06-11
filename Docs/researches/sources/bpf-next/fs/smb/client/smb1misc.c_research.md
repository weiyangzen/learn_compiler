# Research: sources/bpf-next/fs/smb/client/smb1misc.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1misc.c`
- Purpose: SMB1 utility code for header assembly, oplock-break/change-notify recognition, and generic size calculation.
- Important symbols: `header_assemble`, `is_valid_oplock_break`, `smbCalcSize`.
- Dependencies: SMB1 header layout, session/tcon/open-file lists, global `cifs_tcp_ses_lock`, oplock queueing helpers, time/notification structs.
- Integration role: common helpers used by SMB1 request construction and receive-side dispatch.
- Risks: `is_valid_oplock_break` walks shared session/tcon/open-file state under locks and mixes change-notify parsing with oplock parsing; malformed offsets could matter if upstream validation is weak.
- Study notes: `header_assemble` shows the baseline SMB1 header policy, while `is_valid_oplock_break` shows how unsolicited SMB1 notifications are recognized and routed.
