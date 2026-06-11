# Research: sources/bpf-next/fs/smb/client/smb1debug.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1debug.c`
- Purpose: optional SMB1 packet detail dump for debug builds.
- Important symbols: `cifs_dump_detail`.
- Dependencies: `CONFIG_CIFS_DEBUG2`, `server->ops->check_message`, `server->ops->calc_smb_size`, `struct smb_hdr`.
- Integration role: plugged into the SMB1 ops table as the per-protocol debug dumper.
- Risks: debug-only, but correctness depends on `rq_iov[0]` really holding an SMB1 header and on protocol ops being valid.
- Study notes: minimal file; useful mainly to see which header fields are considered primary during diagnosis.
