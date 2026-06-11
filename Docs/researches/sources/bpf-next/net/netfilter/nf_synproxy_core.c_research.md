# Research: sources/bpf-next/net/netfilter/nf_synproxy_core.c

Source group: `group-004111-753dc8b0a530`
Grouped report: `Docs/researches/groups/group-004111-753dc8b0a530_research.md`

## `sources/bpf-next/net/netfilter/nf_synproxy_core.c`
Purpose: Core SYNPROXY implementation for IPv4 and IPv6. It parses TCP options, encodes SYN cookies/timestamp cookies, synthesizes SYN/SYN-ACK/ACK packets, adjusts conntrack sequence/timestamp translation, exposes per-net stats, and registers netfilter hooks.

Important symbols/configuration:
- `synproxy_net_id`, `synproxy_net_ops`: per-net namespace state registration.
- `synproxy_parse_options()`: parses TCP options into `struct synproxy_options`, capturing MSS, window scale, timestamp, SACK-permitted.
- `synproxy_options_size()` / `synproxy_build_options()`: serialize the selected option set back into TCP header options.
- `synproxy_init_timestamp_cookie()` / `synproxy_check_timestamp_cookie()`: encode/decode extra SYNPROXY state into low bits of timestamp fields.
- `synproxy_tstamp_adjust()`: rewrites TCP timestamp option values in-flight based on `nf_conn_synproxy.tsoff` and updates checksum.
- Per-net init: allocates conntrack template (`nf_ct_tmpl_alloc`), adds seqadj and synproxy extensions, allocates percpu stats, and creates `/proc/net/stat/synproxy` if enabled.
- Packet synthesis helpers:
  - IPv4: `synproxy_build_ip`, `synproxy_send_tcp`, `synproxy_send_client_synack`, `synproxy_send_server_syn`, `synproxy_send_server_ack`, `synproxy_send_client_ack`.
  - IPv6 equivalents mirror the above with route lookup via `nf_ip6_route` and `xfrm_lookup`.
- Hook handlers `ipv4_synproxy_hook()` / `ipv6_synproxy_hook()`: state-machine logic keyed off conntrack TCP state (`CLOSE`, `SYN_SENT`, `SYN_RECV`) to validate cookie ACKs, reopen flows, initialize seqadj, and steal/drop packets as needed.
- Hook registration helpers: `nf_synproxy_ipv4_init/fini`, `nf_synproxy_ipv6_init/fini`.

Dependencies:
- Heavy coupling to conntrack TCP state and extensions: `nfct_synproxy`, `nf_ct_seqadj_init`, `nf_conntrack_event_cache`, `nfct_seqadj_ext_add`, `nfct_synproxy_ext_add`.
- SYN cookie helpers: `__cookie_v4_init_sequence`, `__cookie_v4_check`, `nf_ipv6_cookie_init_sequence`, `nf_cookie_v6_check`.
- IPv4/IPv6 output and routing APIs, plus procfs/seq_file for stats.

Integration role:
- Provides the engine used by nftables SYNPROXY expression support, as stated in module description.
- Hooks at `NF_INET_LOCAL_IN` and `NF_INET_POST_ROUTING` just before conntrack confirm, allowing it to interpose on handshake packets and maintain translation state.

Risks:
- TCP option parsing/building must stay wire-compatible; malformed options mostly terminate parsing conservatively, but mistakes here break handshakes.
- Timestamp cookie encoding uses low bits of timestamps; interoperability depends on peers tolerating those semantics.
- Sequence/timestamp adjustment bugs would desynchronize proxied connections in hard-to-debug ways.
- IPv4 and IPv6 paths are largely duplicated; behavior drift between the two implementations is a maintenance risk.

Study notes:
- The core handshake flow is: client SYN observed by rules elsewhere -> SYN/ACK cookie sent -> client ACK validated -> synthetic server SYN sent -> server SYN/ACK reflected into ACK/client ACK pair -> seqadj/tsoff established.
- The percpu stats file reports `syn_received`, `cookie_invalid`, `cookie_valid`, `cookie_retrans`, `conn_reopened`; useful for understanding runtime behavior.
- `snet->tmpl` is a prebuilt confirmed conntrack template used when synthesizing the server-facing SYN.
