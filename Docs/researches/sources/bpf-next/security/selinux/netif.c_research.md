# Research: sources/bpf-next/security/selinux/netif.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/netif.c`
Purpose: maintains an RCU-protected cache mapping `(net namespace, ifindex)` to SELinux interface SID because net devices do not carry SELinux labels directly.

Important symbols/configuration: `SEL_NETIF_HASH_SIZE` and `SEL_NETIF_HASH_MAX` bound cache size; `sel_netif_sid()` is the fast path, `sel_netif_sid_slow()` resolves via `security_netif_sid(dev->name, sid)` and opportunistically caches; notifier removes entries on `NETDEV_DOWN`.

Dependencies/integration: uses `netif_security_struct` from `objsec.h`, kernel netdevice/notifier APIs, and the central policy lookup in `security.h`; initialized by `sel_netif_init()` from the common init path.

Risks/study notes: comment says only init network namespace is effectively supported despite namespace keying; `sel_netif_flush()` uses `list_for_each_entry` while deleting current nodes, which is worth careful review; allocation failure does not fail lookup, only disables caching for that entry.
