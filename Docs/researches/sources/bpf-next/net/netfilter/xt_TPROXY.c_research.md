# Research: sources/bpf-next/net/netfilter/xt_TPROXY.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_TPROXY.c`
- Purpose: iptables `TPROXY` target implementing transparent proxy socket assignment for prerouting packets.
- Key symbols: shared `tproxy_tg4()` core, revision-0/1 IPv4 wrappers, IPv6 v1 target, family-specific defrag enable/disable checks.
- Dependencies: `nf_tproxy_*` lookups, defragmentation modules, packet mark update (`mark_mask`/`mark_value`), TCP/UDP protocol restriction from rule metadata.
- Integration role: `mangle`/prerouting target that binds packets to transparent listeners and accepts or drops based on lookup success.
- Risks/study notes: unlike nft `tproxy`, this target returns `NF_ACCEPT`/`NF_DROP`; rule insertion fails unless protocol is explicitly tcp/udp without inversion.
