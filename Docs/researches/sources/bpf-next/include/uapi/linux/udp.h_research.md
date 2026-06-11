# Research: sources/bpf-next/include/uapi/linux/udp.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/udp.h`
Defines the on-wire UDP header and Linux UDP socket options/encapsulation constants. `struct udphdr` uses endian-tagged fields from `<linux/types.h>`; option IDs like `UDP_SEGMENT` and `UDP_GRO` plus encapsulation types (`UDP_ENCAP_*`) are the other notable ABI surface. Integration is with packet parsers and socket configuration code. Risks are limited to consumers mixing network-byte-order fields with host order and using Linux-specific options/encapsulation modes.
