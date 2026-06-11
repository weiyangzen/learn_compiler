# Research: sources/bpf-next/security/selinux/include/ibpkey.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/ibpkey.h`
- Purpose: public API for Infiniband PKEY SID lookup and cache flush.
- Important symbols: `sel_ib_pkey_flush()`, `sel_ib_pkey_sid()`.
- Dependencies: `flask.h` for `SECINITSID_UNLABELED`; gated by `CONFIG_SECURITY_INFINIBAND`.
- Integration role: gives callers a stable interface while compiling to stubs when Infiniband SELinux support is disabled.
- Risks: stub behavior silently returns `UNLABELED`, so callers must rely on Kconfig to know whether real policy lookup exists.
- Study notes: compare with other SELinux feature headers using the same real-impl vs inline-stub pattern.
