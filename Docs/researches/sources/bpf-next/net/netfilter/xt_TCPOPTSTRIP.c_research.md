# Research: sources/bpf-next/net/netfilter/xt_TCPOPTSTRIP.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_TCPOPTSTRIP.c`
- Purpose: `TCPOPTSTRIP` target replacing selected TCP options with NOP bytes.
- Key symbols: `tcpoptstrip_mangle_packet()`, `optlen()`, family wrappers using direct IPv4 header length or IPv6 extension-header skipping.
- Dependencies: bitmap predicate `tcpoptstrip_test_bit`, incremental TCP checksum repair for each replaced byte.
- Integration role: `mangle`/TCP target that normalizes packets by disabling specific TCP options in place.
- Risks/study notes: does not shrink header, only NOP-fills option bytes; malformed option lengths stop scanning conservatively; fragments are ignored rather than dropped.
