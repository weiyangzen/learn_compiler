# Research: sources/bpf-next/net/netlabel/netlabel_kapi.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_kapi.c`
- Purpose: kernel-facing NetLabel API: configuration helpers, runtime labeling/lookup hooks, category bitmap utilities, and subsystem initialization.
- Important symbols: config APIs `netlbl_cfg_*`; runtime hooks `netlbl_enabled()`, `netlbl_sock_setattr/getattr/delattr()`, `netlbl_conn_setattr()`, `netlbl_req_setattr()`, `netlbl_skbuff_setattr/getattr/err()`, `netlbl_cache_*`; category helpers `netlbl_catmap_*`; `netlbl_init()` as `subsys_initcall`.
- Dependencies: domain hash, unlabeled hash, CIPSO/CALIPSO engines, IP/IPv6 header accessors, audit, atomic protocol counter.
- Integration role: this is the main internal facade consumed by LSM/network code to configure mappings and attach or interpret wire labels at socket/request/skbuff boundaries.
- Risks: many paths return `-ENOENT` when no domain mapping exists, so policy completeness matters; address-selector domain entries cause `netlbl_sock_setattr()` to return `-EDESTADDRREQ` because a destination-specific choice is required; CALIPSO code is heavily `CONFIG_IPV6`-guarded.
- Study notes: `netlbl_enabled()` is purely derived from `netlabel_mgmt_protocount`; initialization logs supported protocols, sets up hashes/Netlink, and installs a default unlabeled-allow policy.
