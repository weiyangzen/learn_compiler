# Research: sources/bpf-next/drivers/hwspinlock/hwspinlock_core.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/hwspinlock_core.c`
Framework implementation for generic hardware spinlocks: registration, lookup, request/free lifecycle, runtime PM/module ownership, OF lock-ID translation, and the public lock/trylock/unlock APIs. Important internals are the radix tree tagged with `HWSPINLOCK_UNUSED`, `__hwspin_trylock()`, `__hwspin_lock_timeout()`, `__hwspin_unlock()`, register/unregister helpers, and managed-resource wrappers. It depends on platform-provided `hwspinlock_ops` and on PM/runtime, module refs, and OF phandle parsing for integration. Critical visible risk: `hwspin_lock_register_single()` drops insertion errors because it always returns `0`, so duplicate/failed registrations would be silently misreported; also, the core assumes backend `trylock()` returns only `0/1`, making nonzero negative backend errors semantically dangerous.
