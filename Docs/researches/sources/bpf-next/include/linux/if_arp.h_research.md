# Research: sources/bpf-next/include/linux/if_arp.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_arp.h`
- Purpose: small kernel-side ARP helper header layered on top of the UAPI ARP definitions.
- Important symbols: `arp_hdr()` fetches the transport header as `struct arphdr`; `arp_hdr_len()` computes protocol-specific ARP packet length from `net_device->type`; `dev_is_mac_header_xmit()` classifies devices that expect L2 headers to be prebuilt on transmit.
- Dependencies/integration: depends on `sk_buff`, `net_device`, device type constants from UAPI, and optional FireWire support.
- Risks: `arp_hdr_len()` varies by hardware type; code assuming Ethernet-style ARP sizing will be wrong for `ARPHRD_IEEE1394`. `dev_is_mac_header_xmit()` is policy-critical for BPF redirect/mirred and virtual tunnel-like devices.
- Study notes: this header is more about transmit-path conventions than ARP parsing.
