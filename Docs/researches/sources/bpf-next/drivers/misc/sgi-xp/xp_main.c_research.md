# Research: sources/bpf-next/drivers/misc/sgi-xp/xp_main.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xp_main.c`
- Purpose: XP base module that owns exported globals/function pointers and mediates channel registration between kernel clients and the XPC implementation.
- Important symbols/config: exported globals `xp_max_npartitions`, `xp_partition_id`, `xp_region_size`, `xp_pa`, `xp_socket_pa`, `xp_remote_memcpy`, `xp_cpu_to_nasid`, memory-protect hooks, `xpc_registrations[]`, `xpc_interface`, and registration functions `xpc_connect()`/`xpc_disconnect()`.
- Dependencies: uses UV init/exit glue from `xp_uv.c`; depends on `is_uv_system()` and mutex-protected registration entries from `xp.h`.
- Integration role: loadable base layer that remains stable even if XPC is absent; callers talk to XP symbols, not directly to XPC internals.
- Risks: registration/unregistration is concurrent with XPC load/unload through interface pointers; validation is mostly `DBUG_ON`, so some argument checking is debug-only.
- Study notes: `xpc_connect()` snapshots requested queue sizing and thread limits into `xpc_registrations`; once set, XPC later consumes those values when establishing per-partition channels.
