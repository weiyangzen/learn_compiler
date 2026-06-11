# Research: sources/bpf-next/fs/smb/server/ksmbd_netlink.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/ksmbd_netlink.h`
- Purpose: userspace ABI definition for kernel-to-userspace ksmbd IPC over generic netlink.
- Important symbols: generic netlink name/version, request/response structs for heartbeat, startup/shutdown, login, share config, tree connect/disconnect, logout, RPC, SPNEGO auth; event enum; user/share/tree/RPC flag and status constants.
- Dependencies: kernel fixed-width integer types; no code except a helper for locating share path payload.
- Integration role: this is a hard ABI contract between ksmbd and its userspace management/auth daemon.
- Risks: struct layout and reserved padding are ABI-stable territory. Any field reordering or size change would break userspace tools. Flexible-array payload parsing depends on exact `payload_sz`/`veto_list_sz` discipline.
- Study notes: the file documents the architecture clearly: kernel server delegates account DB, share config, DCE/RPC services, and Kerberos/SPNEGO auth to userspace. `KSMBD_EVENT_*` request/response numbering intentionally pairs response = request + 1 in many cases.
