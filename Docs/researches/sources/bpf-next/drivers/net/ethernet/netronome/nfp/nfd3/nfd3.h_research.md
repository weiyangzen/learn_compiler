# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/nfd3.h

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/nfd3.h`
- Purpose: shared NFD3 descriptor definitions and datapath function prototypes.
- Important symbols/config:
  - TX descriptor bit definitions: `NFD3_DESC_TX_EOP`, `NFD3_DESC_TX_*`.
  - `struct nfp_nfd3_tx_desc`: exact packed host TX descriptor ABI, including DMA address split, LSO/checksum/VLAN fields, and union views.
  - `struct nfp_nfd3_tx_buf`: software shadow state for skb/XDP/XSK buffers, DMA address, fragment index, packet count, and real length.
  - `CONFIG_NFP_NET_IPSEC` stub for `nfp_nfd3_ipsec_tx()`.
- Dependencies: consumed by `dp.c`, `rings.c`, and `xsk.c`; relies on surrounding `nfp_net` types declared elsewhere.
- Integration role: single source of truth for the NFD3 TX descriptor layout and the common function surface of the NFD3 datapath implementation.
- Risks:
  - Packed descriptor layout is hardware ABI; field changes would be device-breaking.
  - `nfp_nfd3_tx_buf` uses unions to overlay skb/frag/xdp and fragment-state flags; misuse across normal/XDP/XSK rings can corrupt ownership semantics.
- Study notes: memorize `offset_eop`, `flags`, and `vals8[1]` usage; they are central to the ring code.
