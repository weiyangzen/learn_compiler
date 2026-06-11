# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_param.c

Source group: `group-002397-b6a868f6a643`
Grouped report: `Docs/researches/groups/group-002397-b6a868f6a643_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_param.c`
- Purpose: module-parameter parsing and validation for `atl1e`.
- Important symbols/configuration:
  - Per-board arrays via `ATL1E_PARAM`: `tx_desc_cnt`, `rx_mem_size`, `media_type`, `int_mod_timer`.
  - Limits/defaults: `ATL1E_DEFAULT_TX_DESC_CNT`, `ATL1E_DEFAULT_RX_MEM_SIZE`, `INT_MOD_DEFAULT_CNT`, plus min/max bounds.
  - Validation machinery: `struct atl1e_option`, `atl1e_validate_option`, `atl1e_check_options`.
- Dependencies:
  - Depends on `atl1e.h` for adapter/ring/hardware fields and media-type constants.
  - Uses kernel module parameter APIs and netdev logging.
- Integration role:
  - Called from `atl1e_probe()` before software/hardware init completes.
  - Populates `adapter->tx_ring.count`, `adapter->rx_ring.page_size`, `adapter->hw.imt`, and `adapter->hw.media_type`, which later drive ring allocation and link setup.
- Risks:
  - Only validates ranges, not semantic interactions between settings.
  - TX descriptor count is rounded with `& 0xFFFC`, silently forcing 4-entry alignment.
  - Board index beyond `ATL1E_MAX_NIC` just falls back to defaults with notices.
- Study notes:
  - This file is the user-facing tuning surface for the driver.
  - `media_type` is not an ethtool path here; it is module-load configuration that feeds PHY setup later.
