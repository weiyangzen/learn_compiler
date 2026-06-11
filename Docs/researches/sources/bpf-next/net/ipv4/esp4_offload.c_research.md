# Research: sources/bpf-next/net/ipv4/esp4_offload.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/esp4_offload.c`
Purpose: IPv4 ESP GRO/GSO and XFRM offload glue. It lets NIC/XFRM offload paths reuse ESP semantics while segmenting, receiving, or transmitting offloaded encrypted traffic.

Important symbols/configuration: `esp4_gro_receive()` recognizes inbound ESP, reconstructs secpath/XFRM state, and hands to `xfrm_input()`; `esp4_gso_segment()` strips ESP outer crypto framing before delegating segmentation by outer mode; `esp_xmit()` prepares outbound offload metadata, handles fallback to software crypto when hardware features do not match, and supports special UDP-encap correction. `esp_type_offload` wires `input_tail`, `xmit`, and `encap`; `esp4_offload` wires GRO/GSO callbacks.

Dependencies: `xfrm_offload(skb)` metadata, `sec_path`, hardware feature bits such as `NETIF_F_HW_ESP` / `NETIF_F_HW_ESP_TX_CSUM`, outer-mode segmentation helpers, `esp_output_head()` / `esp_output_tail()` from `esp4.c`, and generic inet offload registration.

Integration role: extends the ESP transform into NIC-assisted and GRO/GSO pipelines. It bridges between XFRM state and device capabilities, deciding whether to mark for device transmit or fall back to software encryption, and ensures segmentation happens on the decrypted logical payload shape.

Risks: offload behavior depends on subtle feature negotiation between `skb->dev`, `x->xso.dev`, `gso_partial_features`, and encapsulation type. Header pointer semantics differ from the main XFRM path, especially for UDP encapsulation, and the code explicitly patches `iph->protocol` in one offload case. Sequence number accounting for GSO segments is easy to get wrong.

Study notes: compare `esp_xmit()` with `esp_output()` in `esp4.c`; the differences reveal exactly what the offload path assumes the NIC will do. GRO receive also shows how inbound offloaded packets are reattached to normal XFRM processing.
