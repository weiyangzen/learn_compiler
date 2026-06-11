# Research: sources/bpf-next/net/ipv6/seg6_iptunnel.c

Source group: `group-004082-39670a9bd71d`
Grouped report: `Docs/researches/groups/group-004082-39670a9bd71d_research.md`

## `sources/bpf-next/net/ipv6/seg6_iptunnel.c`
- Purpose: SRv6 lightweight tunnel implementation for inline insertion, IPv6/IP encapsulation, L2 encapsulation, and reduced-SRH variants.
- Important symbols/config: `struct seg6_lwt` with separate input/output `dst_cache`s and optional per-route `tunsrc`; `seg6_build_state`, `seg6_do_srh`, `__seg6_do_srh_inline`, `__seg6_do_srh_encap`, `seg6_do_srh_encap_red`, `seg6_input`, `seg6_output`. Accepted netlink attrs are `SEG6_IPTUNNEL_SRH` and optional `SEG6_IPTUNNEL_SRC`; modes are `INLINE`, `ENCAP`, `ENCAP_RED`, `L2ENCAP`, `L2ENCAP_RED`.
- Dependencies: IPv6 routing/output helpers, netfilter hooks, dst cache, per-net SRv6 tunnel source from `seg6.c`, and optional HMAC generation from `seg6_hmac.c`.
- Integration role: this is the SRv6 datapath lwt module registered under `LWTUNNEL_ENCAP_SEG6`. It rewrites packets according to the configured mode, resolves/caches the next route after rewrite, and participates in both ingress and egress redirection.
- Risks: mode-specific skb surgery is complex: preserving headers, computing outer flowlabel, handling offloads, keeping `IP6CB(skb)->iif` for non-IPv6 payloads, and avoiding dst cache loops by comparing `lwtstate`. Reduced-SRH logic has a special fast path that skips the SRH entirely when only one SID remains and no HMAC is present.
- Study notes: `set_tun_src` documents source-address precedence clearly: per-route, then per-netns, then dynamic resolution. The most important split is between `seg6_do_srh` mode dispatch and the three concrete transforms: inline, full encap, and reduced encap.
