# Research: sources/bpf-next/net/netfilter/nft_synproxy.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/nft_synproxy.c`
- Purpose: nftables `synproxy` expression/object that intercepts TCP SYN/ACK handshakes and delegates cookie/SYNPROXY logic to `nf_synproxy`.
- Key symbols: `struct nft_synproxy { struct nf_synproxy_info info; }`, `nft_synproxy_policy`, `nft_synproxy_do_eval()`, dual registration as `nft_expr_type` and `nft_object_type`.
- Dependencies: conntrack namespace refs via `nf_ct_netns_get/put`, per-net synproxy init/fini, TCP option parsing via `synproxy_parse_options()`, IPv4/IPv6 helpers behind `CONFIG_NF_TABLES_IPV6`.
- Integration role: valid only for `NFPROTO_IPV4/IPV6/INET` and `LOCAL_IN`/`FORWARD`; steals or drops packets by setting `regs->verdict.code`.
- Risks/study notes: runtime updates use `WRITE_ONCE/READ_ONCE` for `info`; checksum and TCP parsing failures hard-drop; `NFPROTO_INET` needs matched init/fini ordering for both families.
