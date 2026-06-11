# Research: sources/bpf-next/fs/smb/client/netlink.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/netlink.c`
- Purpose: registers the CIFS generic-netlink family and its SWN notification command/group.
- Important symbols/config: `cifs_genl_policy`, `cifs_genl_ops`, `cifs_genl_mcgrps`, `cifs_genl_family`, `cifs_genl_init()`, `cifs_genl_exit()`. Only visible command is `CIFS_GENL_CMD_SWN_NOTIFY` routed to `cifs_swn_notify`.
- Dependencies: generic netlink core and the CIFS SWN implementation in `cifs_swn.h`.
- Integration role: userspace can subscribe to multicast notifications and send SWN-related netlink messages through this family.
- Risks/study notes: policy validation is mostly attribute-typed and uses relaxed validation flags for the command; actual semantic checking must happen in `cifs_swn_notify()`.
