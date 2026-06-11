# Research: sources/bpf-next/fs/smb/client/cifs_swn.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_swn.c`
- Purpose: Service Witness Notification (SWN) client-side registration, notification handling, and reconnect steering for CIFS.
- Important symbols/configuration: global `idr` plus mutex track `struct cifs_swn_reg`; `cifs_swn_send_register_message()` / `_unregister_message()` build generic-netlink multicast messages with network/share/IP/auth info; `cifs_get_swn_reg()` deduplicates registrations by host/share; `cifs_swn_notify()` handles resource-change and client-move events; `cifs_swn_reconnect()` stores a new destination address, re-registers, and signals reconnect.
- Dependencies: generic netlink, CIFS tree/session/server objects, hostname/share extraction helpers, authentication-type selection, and reconnect signaling.
- Integration role: userspace-assisted HA/failover path. Kernel tracks registrations, userspace witness daemon speaks the witness protocol, and notifications feed back into CIFS reconnect logic.
- Risks: registration lifetime is refcounted and keyed by extracted strings, so parser bugs or case-folding mismatches would duplicate registrations; `cifs_swn_register()` intentionally swallows send failure and relies on later retry; NTLM registration messages may include username/password data in netlink attributes.
- Study notes: client-move handling preserves the old port while swapping destination IP; IP notifications are enabled only for scale-out shares.
