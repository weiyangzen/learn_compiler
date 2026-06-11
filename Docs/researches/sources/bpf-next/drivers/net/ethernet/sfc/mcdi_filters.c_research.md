# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_filters.c

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_filters.c`
- Purpose: firmware-backed RX filter management and RSS context management for EF10-class devices, with a software shadow table to compensate for write-only firmware filter state.
- Important symbols/config:
  - Filter ID encoding: `efx_mcdi_filter_make_filter_id`, `efx_mcdi_filter_get_unsafe_id`, `efx_mcdi_filter_get_unsafe_pri`.
  - Match translation: `efx_mcdi_filter_push_prep_set_match_fields`, `efx_mcdi_filter_mcdi_flags_from_spec`, `efx_mcdi_filter_match_flags_from_mcdi`.
  - Core operations: `efx_mcdi_filter_insert_locked`, `efx_mcdi_filter_remove_internal`, `efx_mcdi_filter_table_restore`, `efx_mcdi_filter_sync_rx_mode`.
  - Table sizing/search policy: `EFX_MCDI_FILTER_TBL_ROWS`, `EFX_EF10_FILTER_SEARCH_LIMIT`.
  - RSS handling: `efx_mcdi_filter_alloc_rss_context`, `efx_mcdi_filter_populate_rss_table`, `efx_mcdi_pf_rx_push_rss_config`, `efx_mcdi_vf_rx_push_rss_config`.
  - Encapsulation-aware defaults cover plain, VXLAN, NVGRE, and GENEVE, IPv4 and IPv6.
- Dependencies:
  - Consumes filter semantics from `filter.h` and driver state from `nic.h`/`rx_common.h`.
  - Uses MCDI commands `FILTER_OP`, `GET_PARSER_DISP_INFO`, and multiple `RSS_CONTEXT_*` operations.
  - Locks with `efx->filter_sem`, table `rw_semaphore`, and ethtool RSS mutex; integrates with netdev UC/MC address lists and optional ARFS (`CONFIG_RFS_ACCEL`).
- Integration role:
  - Maintains the authoritative software view of installed filters, default mismatch filters, per-VLAN filters, and RSS contexts across firmware resets.
  - Supplies user-visible/filtering control paths with stable IDs even though firmware uses opaque 64-bit handles.
- Risks:
  - Shadow state must stay synchronized with firmware handles; restore/removal bugs can leak stale filters or drop software references.
  - Search is bounded to 200 probes, so pathological collision patterns degrade into `-EBUSY`.
  - Promiscuous fallback is intentional when address-list programming overflows or partial insertion fails.
  - RSS shared-context fallback can silently lose custom indirection behavior or reduce spread when exclusive contexts are unavailable.
  - Restore after MC reboot discards filters whose match masks are no longer supported by current firmware capabilities.
- Study notes:
  - Follow the lifecycle: probe match capabilities -> insert/remove shadow entries -> mark old -> sync address/VLAN state -> restore after reboot.
  - Multicast behavior differs materially depending on `mc_chaining`.
  - The RSS section is effectively a second subsystem embedded in this file.
