# Research: sources/bpf-next/security/selinux/ss/sidtab.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/sidtab.c`
Purpose: SID table implementation with fast SID→context storage, reverse context→SID hash lookup, live conversion support during policy reload, and optional SID→string cache.

Important symbols/configuration: `sidtab_init()`, `sidtab_set_initial()`, `sidtab_context_to_sid()`, `sidtab_search_entry()`, `sidtab_convert()`, `sidtab_cancel_convert()`, `sidtab_freeze_begin/end()`, and `sidtab_destroy()`. The table uses a tree of fixed-size inner/leaf nodes plus `context_to_sid` hash buckets. Optional cache code is compiled under `CONFIG_SECURITY_SELINUX_SID2STR_CACHE_SIZE > 0`.

Dependencies: context comparison/copy/hash helpers, RCU hashtables, spinlocks, and `services_convert_context()` for reload-time conversion.

Integration role: runtime SID authority for SELinux. `services.c` uses it for almost every SID/context query and for converting old SIDs into a newly loaded policy.

Risks: correctness depends on memory ordering (`smp_load_acquire`, `smp_store_release`) and `frozen`/`convert` state under spinlock. `sidtab_context_to_sid()` performs dual insertion into current and converting sidtabs; failure handling must unwind partially built contexts correctly. `sidtab_search_core()` falls back to `SECINITSID_UNLABELED` when lookup fails or context is invalid unless `force` is used, which is a deliberate semantic choice to understand.

Study notes: the main structure is not a flat array; read `sidtab_level_from_count()`, `sidtab_do_lookup()`, then `sidtab_context_to_sid()`. The conversion path is designed so new SID allocations can continue while a full reload conversion runs.
