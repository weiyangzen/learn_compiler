# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt.h

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt.h`
- Purpose: master private header for the `bnxt_en` driver. It defines hardware descriptor/completion layouts, ring/doorbell math, per-ring and per-device state, firmware/resource capability flags, health state, filter/VNIC/link bookkeeping, and the driver-wide function prototypes used across the BNXT implementation.
- Important symbols/configuration: packed HW-facing structs (`tx_bd`, `tx_bd_ext`, `rx_bd`, `tx_cmp`, `rx_cmp`, TPA variants, `nqe_cn`) plus many bitfield macros; ring sizing/page selection (`BNXT_PAGE_SHIFT`, `RX_DESC_CNT`, `BNXT_MAX_*_DESC_CNT`); opaque/completion index helpers (`SET_TX_OPAQUE`, `TX_CMP_SQ_CONS_IDX`, `RING_*`, `NEXT_*`); doorbell formats (`DB_*`, `DBR_*`) and write helpers (`bnxt_writeq*`, `bnxt_db_write*`); central runtime structs (`bnxt`, `bnxt_napi`, `bnxt_{rx,tx,cp}_ring_info`, `bnxt_vnic_info`, `bnxt_link_info`, `bnxt_fw_health`, `bnxt_ctx_mem_type`).
- Dependencies: heavily tied to Linux net/core APIs (`net_device`, NAPI, XDP, page_pool, ethtool, devlink, DIM, rhashtable) and BNXT firmware/HWRM ABI constants from Broadcom headers. Many macros assume little-endian wire layout and chip-generation-specific behavior (`P3/P4/P5/P7`, PF vs VF, SR-IOV, TEE, DCB, FLOWER, DEBUG_FS).
- Integration role: every BNXT source file depends on this for shared ABI definitions and for navigating the object graph: `bnxt` owns NAPI objects, which own completion rings and point to RX/TX rings; VNIC/filter/devlink/DCB/coredump code all hang off fields declared here.
- Risks: easy to break HW ABI via wrong packing/bit masks; ring wrap logic depends on producer/consumer masks and toggle bits; ordering-sensitive MMIO paths differ on 32-bit vs 64-bit and P5+ vs older chips; many feature gates are compile-time and firmware-capability dependent, so state combinations are complex.
- Study notes: start with `struct bnxt`, then `bnxt_napi` and ring structs, then descriptor/completion formats, then capability/state flags. The inline helpers at the end show the key invariants for TX availability, ext-BD setup, doorbells, SR-IOV checks, and RSS hash interpretation.
