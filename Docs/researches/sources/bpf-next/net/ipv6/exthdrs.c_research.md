# Research: sources/bpf-next/net/ipv6/exthdrs.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/exthdrs.c`
- Purpose: IPv6 extension-header receive-side processing and outbound header construction/duplication.
- Important symbols: `ip6_parse_tlv()` validates TLV options and dispatches known handlers; receive handlers include `ipv6_destopt_rcv()`, `ipv6_rthdr_rcv()`, `ipv6_srh_rcv()`, `ipv6_rpl_srh_rcv()`, and hop handlers for RA/IOAM/Jumbo/CALIPSO; outbound helpers include `ipv6_push_*()`, `ipv6_renew_options()`, and `__fl6_update_dst()`.
- Dependencies: ICMPv6 error generation, CALIPSO, SRv6/RPL/IOAM subsystems, optional MIP6/XFRM checks, IPv6 txoption structures, protocol registration via `inet6_add_protocol()`.
- Integration role: this is the main extension-header execution engine: it validates/acts on inbound routing/destination/hop-by-hop headers and provides common builders/copy-on-write helpers for outbound tx options.
- Risks: parser limits depend on sysctls and must avoid overruns; receive paths can reroute and reinject packets, including loopback recursion with hop-limit decrement; option-building code assumes caller reserved exact headroom and that header types/ordering are valid.
- Study notes: separate the file mentally into “receive parser/handlers” and “transmit constructors”. `ipv6_renew_options()` and `__ipv6_fixup_options()` are especially important for socket option mutation elsewhere in the stack.
