# Research: sources/bpf-next/fs/smb/client/netlink.h

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/netlink.h`
- Purpose: minimal header exposing CIFS generic-netlink init/exit and the exported family object.
- Important symbols/config: `extern struct genl_family cifs_genl_family;`, `cifs_genl_init()`, `cifs_genl_exit()`.
- Dependencies: generic-netlink declarations from the includer side.
- Integration role: lets other SMB client units register/unregister or reference the family without pulling in `netlink.c`.
- Risks/study notes: no logic here; usefulness is purely linkage/API surface.
