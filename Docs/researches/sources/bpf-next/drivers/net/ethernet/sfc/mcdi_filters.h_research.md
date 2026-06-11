# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_filters.h

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_filters.h`
- Purpose: declarations and shared data structures for MCDI filter/RSS management.
- Important symbols/config:
  - Address list maxima: `EFX_EF10_FILTER_DEV_UC_MAX`, `EFX_EF10_FILTER_DEV_MC_MAX`.
  - `enum efx_mcdi_filter_default_filters`: indices for per-VLAN default/mismatch filter slots, including tunnel variants.
  - `struct efx_mcdi_filter_vlan`: per-VLAN shadow IDs for UC/MC/default filters.
  - `struct efx_mcdi_filter_table`: capability-derived match list, shadow entries with firmware handles, promisc/VLAN/RSS restore flags, multicast chaining flag, VLAN list.
  - `EFX_MCDI_FILTER_TBL_ROWS` documents the software shadow table size assumption.
- Dependencies:
  - Depends on `filter.h` types and `mcdi_pcol.h` command metadata.
  - APIs are implemented in `mcdi_filters.c`.
- Integration role:
  - Central schema for all higher-level filter operations and reset restoration.
- Risks:
  - Fixed UC/MC list capacities drive fallback to promiscuous handling when exceeded.
  - Entry `spec` packs a pointer plus flag bits into `unsigned long`; correctness depends on pointer alignment.
- Study notes:
  - This header explains the software shadow model and why Linux-facing filter IDs differ from firmware handles.
