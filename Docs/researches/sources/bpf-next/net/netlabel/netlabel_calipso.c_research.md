# Research: sources/bpf-next/net/netlabel/netlabel_calipso.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_calipso.c`
- Purpose: Generic Netlink control plane for NetLabel CALIPSO plus a wrapper layer that dispatches all CALIPSO engine operations through a registered `netlbl_calipso_ops` table.
- Important symbols: `netlbl_calipso_ops_register()`, `netlbl_calipso_add()/list()/listall()/remove()`, `netlbl_calipso_gnl_family`, `calipso_genl_policy`, and the wrapper APIs `calipso_doi_add/getdef/putdef/remove/walk`, `calipso_sock_*`, `calipso_req_*`, `calipso_skbuff_*`, `calipso_cache_*`.
- Dependencies: Generic Netlink, `netlabel_domainhash` for removing domain mappings before DOI deletion, `netlabel_mgmt_protocount`, and an out-of-file CALIPSO engine that installs `calipso_ops`.
- Integration role: user space can add/remove/list CALIPSO DOI definitions here; the rest of NetLabel uses the wrapper functions instead of calling engine internals directly.
- Risks: this file only handles `CALIPSO_MAP_PASS` in `netlbl_calipso_add()`, so other mapping types are unsupported here; if `calipso_ops` is unset, most wrappers fail with `-ENOMSG` and add returns `-EOPNOTSUPP`; correctness depends on the registered ops honoring refcounting and concurrency contracts.
- Study notes: the file is mostly an indirection boundary. The real packet/DOI logic is intentionally externalized behind `netlbl_calipso_ops`.
