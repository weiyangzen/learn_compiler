# Research: sources/bpf-next/net/ipv6/esp6_offload.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/esp6_offload.c`
- Purpose: GRO/GSO and XFRM device offload glue for IPv6 ESP.
- Important symbols: `esp6_gro_receive()` attaches inbound packets to XFRM/GRO state, `esp6_gso_segment()` segments outbound ESP GSO packets, `esp6_xmit()` prepares hardware/software offload transmission, and `esp6_input_tail()` finishes inbound processing after crypto offload.
- Dependencies: `xfrm_offload`, secpath management, IPv6 offload registration, generic GSO/GRO callbacks, ESP core helpers from `esp6.c`, hardware feature flags like `NETIF_F_HW_ESP`.
- Integration role: bridges the generic offload framework with IPv6 ESP semantics, including extension-header scanning to find the ESP `nexthdr` slot and preserving sequence-number state for segmented packets.
- Risks: feature negotiation is easy to get wrong; software fallback and HW-offload paths diverge in when they add trailer/auth data; GRO path mutates secpath/XFRM bookkeeping and assumes a valid SPI lookup before handing to `xfrm_input()`.
- Study notes: compare `esp6_xmit()` with `esp6_output()` in the core file to see what work is skipped or deferred when HW offload is active.
