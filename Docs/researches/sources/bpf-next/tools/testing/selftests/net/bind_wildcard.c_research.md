# Research: sources/bpf-next/tools/testing/selftests/net/bind_wildcard.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bind_wildcard.c`
Large matrix test for IPv4, IPv6, and IPv4-mapped IPv6 wildcard/local binding conflicts under plain bind, `SO_REUSEADDR`, and `SO_REUSEPORT`. The core is the massive variant table encoding expected `errno` values for eight subsequent bind attempts after two seed sockets, with optional `IPV6_V6ONLY`. Integration role is as an executable specification for wildcard conflict rules across address families. Study note: the variant table is the main artifact here; if behavior changes, expected arrays are the canonical diff point.
