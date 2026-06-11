# Research: sources/bpf-next/crypto/algapi.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/algapi.c`
Low-level crypto algorithm registry and template/instance manager. It owns registration, duplicate/conflict checks, self-test larval handling, template lookup, spawn tracking, dependency removal, async queue helpers, and common utility functions like `crypto_inc()`.

Important symbols: `crypto_register_alg()`, `crypto_unregister_alg()`, `crypto_register_template()`, `crypto_register_instance()`, `crypto_grab_spawn()`, `crypto_spawn_tfm()`, `crypto_remove_spawns()`, `crypto_alg_tested()`, and `crypto_check_attr_type()`. The file also initializes proc/self-test startup with `late_initcall`.

Dependencies include the global crypto lists/semaphores from `internal.h`, FIPS/signature checks, workqueues, and the notifier chain used by `cryptomgr`. Every algorithm type and template in this subset integrates through this layer.

Risks/study notes: lifetime and dependency handling are subtle, especially larval/test state and spawn resurrection/removal. FIPS mode can panic on bad module signatures. Template instance teardown is deferred through workqueues once refcounts hit the sentinel state.
