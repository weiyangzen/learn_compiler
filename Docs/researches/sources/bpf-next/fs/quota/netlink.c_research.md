# Research: sources/bpf-next/fs/quota/netlink.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/netlink.c`
- **Purpose:** Generic netlink interface for quota warnings.
- **Important symbols/config:** Defines family `quota_genl_family` with name `"VFS_DQUOT"`, version `1`, and multicast group `"events"`. Main exported entry point is `quota_send_warning`.
- **Dependencies:** Uses generic netlink helpers (`genlmsg_new`, `genlmsg_put`, `nla_put_*`, `genlmsg_multicast`) and quota ID conversion via `from_kqid_munged`. Uses `current_uid()` to report the actor causing the warning.
- **Integration role:** `dquot.c` calls `quota_send_warning()` after warning preparation; filesystems not using full dquot infrastructure can also emit warnings through this common channel.
- **Risks:** Allocation/composition failures only log and drop the notification. Message sizing is precomputed manually, so attribute additions would need coordinated updates. IDs are emitted in `init_user_ns`, not caller namespace.
- **Study notes:** Useful for ABI tracing: warning payload carries quota type, exceeded ID, warning code, device major/minor, and causing UID.
