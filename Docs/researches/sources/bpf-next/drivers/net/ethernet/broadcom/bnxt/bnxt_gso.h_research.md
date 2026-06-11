# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.h`
- Purpose: declares the software USO interface and descriptor sizing helpers.
- Important symbols/config: `BNXT_SW_USO_MAX_SEGS` hard-caps software UDP segmentation; `BNXT_SW_USO_MAX_DESCS` documents worst-case descriptor consumption; `bnxt_inline_avail()` and `bnxt_min_tx_desc_cnt()` are inline helpers affecting queue-stop logic and minimum TX ring sizing.
- Dependencies: uses `MAX_SKB_FRAGS`, `netdev_features_t`, and driver ring/flag types from core headers.
- Integration role: ties software USO support into feature negotiation and ring-size validation, notably via `bnxt_set_ringparam()` in `bnxt_ethtool.c`.
- Risks: descriptor math is ABI-sensitive; if TX layout changes, `BNXT_SW_USO_MAX_DESCS` must stay conservative or ring validation becomes unsound.
- Study notes: this header is the contract explaining why non-USO-capable devices need larger TX rings when `NETIF_F_GSO_UDP_L4` is enabled.
