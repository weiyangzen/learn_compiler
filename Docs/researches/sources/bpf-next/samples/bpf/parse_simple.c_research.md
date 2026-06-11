# Research: sources/bpf-next/samples/bpf/parse_simple.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/parse_simple.c`
Simpler BPF parser using raw pointer arithmetic plus one upfront length check to inspect Ethernet/IPv4/UDP headers and drop packets to port 9. It depends on kernel networking structs and `ip_is_fragment` from `<net/ip.h>`. Integration role is educational: demonstrate the verifier-friendly “single bounds check then typed access” pattern. Risk is that it only handles fixed-layout, non-VLAN, IPv4-without-options traffic.
