# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.c

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.c`
- Purpose: software UDP GSO/USO transmit path for hardware lacking native UDP GSO capability.
- Important symbols/config: `bnxt_sw_udp_gso_xmit()` is the main entry; `bnxt_sw_gso_lhint()` chooses descriptor length hints; uses `BNXT_SW_GSO_LAST`/`BNXT_SW_GSO_MID` state stored in TX buffers and inline-header ring slots.
- Dependencies: kernel TSO/GSO helpers (`tso_start`, `tso_build_hdr`, `tso_dma_map_*`), PCI DMA APIs, TX descriptor helpers/macros from `bnxt.h` and HSI definitions.
- Integration role: segments a UDP GSO skb into multiple normal TX descriptors, writes per-segment inline headers, sets checksum/VLAN/CFA metadata, and relies on normal TX completion/unmap handling.
- Risks: correctness depends on strict descriptor accounting, inline-slot availability, and delayed DMA unmap assignment to the last BD touching each mapped region; misuse would corrupt headers or leak mappings. It also drops the skb on any setup failure rather than falling back.
- Study notes: read alongside `bnxt_gso.h` and TX completion code elsewhere; the comments explain why BD pressure checks alone are insufficient.
