# Research: sources/bpf-next/samples/bpf/parse_ldabs.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/parse_ldabs.c`
Legacy packet parser sample using classic direct packet access helpers (`load_byte`, `load_half`) to drop IPv4 UDP packets to port 9, ignoring fragments. Important pieces are `ip_is_fragment`, `DEFAULT_PKTGEN_UDP_PORT`, and the `SEC("ldabs")` hook. Dependencies are `bpf_legacy.h` plus basic IP/UDP header layouts. Study note: this is valuable mainly as a contrast with newer bounds-checked parsing styles; risk is readability and dependence on legacy helper idioms.
