# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_configfs.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_configfs.c`
- Purpose: exposes iSCSI target configuration and runtime status through configfs and registers the iSCSI fabric ops with target core.
- Important symbols: portal enable/disable helpers `lio_target_np_driver_show/store()`; network portal creation/removal `lio_target_call_addnptotpg()`/`lio_target_call_delnpfromtpg()`; many `CONFIGFS_ATTR` macro expansions for NACL, TPG, auth, params; `iscsi_ops` fabric vtable.
- Dependencies: configfs, target core fabric APIs, transport-layer helpers, statistics config items, auth/node attribute setters, and portal-group lifecycle functions.
- Integration role: this is the user-kernel control plane for creating TIQNs/TPGs/NPs/ACLs, adjusting auth and parameter negotiation defaults, and wiring target core callbacks to the iSCSI fabric implementation.
- Risks: many string stores use `snprintf(auth->name, ...)` directly from configfs input, preserving trailing newline unless userspace strips it; capability checks protect secrets but values are still stored in plain memory; portal parsing is manual and easy to misread for IPv6 bracket handling.
- Study notes: the file is mostly macro-generated configfs plumbing; the high-value parts are portal parsing, auth flag bookkeeping, discovery-auth enforcement, and the final `iscsi_ops` table.
