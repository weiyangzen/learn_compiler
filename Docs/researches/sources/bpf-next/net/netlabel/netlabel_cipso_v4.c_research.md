# Research: sources/bpf-next/net/netlabel/netlabel_cipso_v4.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_cipso_v4.c`
- Purpose: Generic Netlink control plane for CIPSOv4 DOI definitions and mappings.
- Important symbols: `netlbl_cipsov4_add_common()` parses DOI plus tag list; `netlbl_cipsov4_add_std()/add_pass()/add_local()` build `struct cipso_v4_doi` for `CIPSO_V4_MAP_TRANS/PASS/LOCAL`; `netlbl_cipsov4_list()` serializes a DOI back to Netlink; `netlbl_cipsov4_remove()` removes dependent domain mappings before deleting the DOI.
- Dependencies: `net/cipso_ipv4.h` engine APIs such as `cipso_v4_doi_add/getdef/putdef/remove/walk`, `netlabel_domainhash`, Generic Netlink, and `netlabel_mgmt_protocount`.
- Integration role: this is the IPv4 labeled-protocol configuration endpoint registered by `netlbl_cipsov4_genl_init()`.
- Risks: nested Netlink parsing is dense and allocation-heavy; `netlbl_cipsov4_list()` uses a retry loop with a hardcoded growth cap of `4x`, so very large replies can still fail; transition-map creation depends on well-formed level/category pairs and manually sizes arrays from max seen indices.
- Study notes: the file translates nested Netlink data into the bidirectional lookup arrays used by the CIPSO engine, including inverse `local` and `cipso` tables for levels and categories.
