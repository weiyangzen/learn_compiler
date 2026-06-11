# Research: sources/bpf-next/net/netlabel/netlabel_unlabeled.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_unlabeled.c`
- Purpose: fallback policy for unlabeled traffic, including static per-interface/per-prefix secid mappings, accept/drop behavior, Generic Netlink administration, and device-notifier cleanup.
- Important symbols: unlabeled hash types `netlbl_unlhsh_tbl`, `netlbl_unlhsh_iface`, `netlbl_unlhsh_addr4/6`; globals `netlbl_unlhsh`, `netlbl_unlhsh_def`, `netlabel_unlabel_acceptflg`; hash/mutation helpers `netlbl_unlhsh_add/remove`; packet lookup `netlbl_unlabel_getattr()`; default boot config `netlbl_unlabel_defconf()`.
- Dependencies: RCU/spinlocks, address-list helpers, netdevice notifier, security secctx<->secid conversion, Generic Netlink, `netlabel_mgmt_protocount`.
- Integration role: provides fallback secattrs for incoming unlabeled packets and the userspace API for configuring those mappings and the global accept flag.
- Risks: `netlbl_unlhsh_add_addr6()` returns `0` even if `netlbl_af6list_add()` fails, which looks like a visible bug because the stored `ret_val` is ignored; code explicitly uses `init_net` only; device cleanup keys off `NETDEV_DOWN`, potentially earlier than unregister.
- Study notes: matching is interface-first, then longest-prefix-style address-list search. If no static match exists, `netlabel_unlabel_acceptflg` determines whether unlabeled packets are tolerated.
