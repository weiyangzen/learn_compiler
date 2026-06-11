# Research: sources/bpf-next/security/selinux/ss/sidtab.h

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/sidtab.h`
Purpose: declarations and layout for the SID table, including tree geometry, conversion metadata, and optional string-cache hooks.

Important symbols/configuration: `struct sidtab_entry`, `union sidtab_entry_inner`, `SIDTAB_*` size/level macros, `struct sidtab_convert_params`, and `struct sidtab`. Inline `sidtab_search()`/`sidtab_search_force()` return contexts directly. Hash size is configured by `CONFIG_SECURITY_SELINUX_SIDTAB_HASH_BITS`.

Dependencies: Linux spinlocks/log2/hashtable plus `context.h`; conversion args come from `services.h`.

Integration role: shared contract for SELinux runtime code, especially `services.c` and `sidtab.c`.

Risks: tree sizing macros are page- and type-size-dependent; changing node layout affects capacity and level calculations. `count` is read lock-free and must only grow monotonically. Cache APIs are no-ops when the config is disabled, so callers must tolerate `-ENOENT`.

Study notes: the comments are important here; they explain which fields are lock-free, spinlock-protected, or RCU-visible.
