# Research: sources/bpf-next/security/selinux/ibpkey.c

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/ibpkey.c`
- Purpose: caches Infiniband PKEY-to-SID mappings so per-access permission checks do not repeatedly query policy.
- Important symbols: `SEL_PKEY_HASH_SIZE`, `SEL_PKEY_HASH_BKT_LIMIT`, `struct sel_ib_pkey`, `sel_ib_pkey_sid()`, `sel_ib_pkey_sid_slow()`, `sel_ib_pkey_flush()`, `sel_ib_pkey_init()`.
- Dependencies: `ibpkey.h` API, `objsec.h` for `pkey_security_struct`, RCU lists/spinlocks, and `security_ib_pkey_sid()` from the security server.
- Integration role: used from the Infiniband hook path in `hooks.c` (`selinux_ib_pkey_access()`), and flushed on AVC policy reset by `selinux_lsm_notifier_avc_callback()`.
- Risks: cache buckets are capped by dropping the tail entry rather than true LRU; slow-path lookup runs under `spin_lock_irqsave()`, so any future policy lookup path must remain non-sleeping; duplicate inserts are prevented by recheck under the lock.
- Study notes: this mirrors SELinux’s network SID caches conceptually; compare with `netif/netnode/netport` implementations if studying cache patterns.
