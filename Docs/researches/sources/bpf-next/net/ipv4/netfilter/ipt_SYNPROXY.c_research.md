# Research: sources/bpf-next/net/ipv4/netfilter/ipt_SYNPROXY.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/ipt_SYNPROXY.c`
- Purpose: IPv4 xtables `SYNPROXY` target to terminate client handshake with syncookies before forwarding/conntracking the real backend connection.
- Important symbols: `synproxy_tg4()` validates TCP checksum, parses SYN options, sends SYNACK cookie replies for initial SYNs, and validates final ACKs; `synproxy_tg4_check()` requires TCP rules and acquires conntrack + per-net synproxy state; `synproxy_tg4_destroy()` releases that state.
- Dependencies: conntrack namespace refcounting, generic synproxy helpers (`nf_synproxy_*`), xtables target ABI, TCP header parsing.
- Integration role: target module for INPUT/FORWARD chains where SYN flood protection is desired.
- Risks: correctness depends on TCP option parsing and checksum validation; module lifecycle must pair per-net synproxy init/fini with conntrack namespace gets/puts.
- Study notes: this is stateful compared with most targets; read alongside generic `nf_synproxy` code if deeper behavior matters.
