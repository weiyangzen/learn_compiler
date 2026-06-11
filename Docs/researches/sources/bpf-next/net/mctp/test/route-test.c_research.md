# Research: sources/bpf-next/net/mctp/test/route-test.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/test/route-test.c`
- Purpose: KUnit coverage for fragmentation, input routing, reassembly, key matching, multi-network behavior, flow metadata, gateway routing, neighbour-based output, and bind precedence.
- Important symbols: large parameterized suites around `mctp_do_fragment_route`, `mctp_dst_input`, `mctp_local_output`, bind lookup cases, gateway MTU cases.
- Dependencies: test helpers from `utils.h`, direct inclusion into `route.c`, optional `CONFIG_MCTP_FLOWS`.
- Integration role: exercises internal static functions and protocol invariants that are otherwise hard to test externally.
- Risks: tests rely on intimate knowledge of internal queues/lists/refcounts; if internals change, many tests become brittle. One desc helper prints `msgsize`/`mtu` reversed in the string, which is cosmetic but misleading.
- Study notes: especially valuable for understanding tag/key matching rules, fragment sequencing, loop detection, and network-ID separation.
