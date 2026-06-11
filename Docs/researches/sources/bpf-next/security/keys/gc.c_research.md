# Research: sources/bpf-next/security/keys/gc.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/gc.c`
- Purpose: garbage collector for keys, expired links, and dead key types.
- Important symbols: `key_gc_delay`, worker/timer `key_gc_work` and `key_gc_timer`, dead-type marker `key_type_dead`, flags `KEY_GC_*`, `key_schedule_gc()`, `key_set_expiry()`, `key_schedule_gc_links()`, `key_gc_keytype()`, `key_gc_unused_keys()`, and `key_garbage_collector()`.
- Dependencies/config: key serial RB tree, keyring GC helpers, RCU, timers, workqueues, and watch notifications.
- Integration role: deferred cleanup engine that decouples key reference drops, expiry, keytype unregistration, and link reaping from fast paths.
- Risks/study notes: dead-keytype reaping is a multi-pass state machine; correctness depends on RCU grace periods between link cleanup and payload destruction; many paths intentionally drop/reacquire the serial-tree lock mid-scan.
