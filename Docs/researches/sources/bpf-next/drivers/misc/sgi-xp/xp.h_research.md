# Research: sources/bpf-next/drivers/misc/sgi-xp/xp.h

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xp.h`
- Purpose: public XP/XPC interface header defining return codes, registration structures, lightweight wrapper APIs, and architecture callback hooks shared by XP and its kernel users.
- Important symbols/config: partition limits `XP_MAX_NPARTITIONS_*`, channel constants `XPC_MEM_CHANNEL`/`XPC_NET_CHANNEL`, message sizing `XPC_MSG_SIZE()`, error enum `enum xp_retval`, callback types `xpc_channel_func`/`xpc_notify_func`, `struct xpc_registration`, `struct xpc_interface`, inline wrappers `xpc_send()`, `xpc_send_notify()`, `xpc_received()`, `xpc_partid_to_nasids()`.
- Dependencies: optionally includes UV headers; depends on global interface pointers exported by `xp_main.c`.
- Integration role: the API contract that decouples XPC users from the XPC implementation module.
- Risks: enum values are effectively ABI for callers and logs; wrapper behavior depends on interface pointers being non-NULL, returning `xpNotLoaded` otherwise; message size alignment differs on UV vs non-UV.
- Study notes: `xpc_registrations` and `xpc_interface` are the two core indirection points: one tracks user registrations, the other tracks whether XPC is actually loaded.
