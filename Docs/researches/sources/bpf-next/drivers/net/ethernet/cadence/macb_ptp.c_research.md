# Research: sources/bpf-next/drivers/net/ethernet/cadence/macb_ptp.c

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/cadence/macb_ptp.c`
- Implements GEM hardware timestamping and PTP clock support using the TSU registers and timestamp-extended DMA descriptors.
- Important symbols:
  - Descriptor accessor: `macb_ptp_desc()` computes the timestamp extension position based on 32/64-bit DMA layout.
  - PHC operations: `gem_tsu_get_time`, `gem_tsu_set_time`, `gem_ptp_adjfine`, `gem_ptp_adjtime`, backed by `gem_ptp_caps_template`.
  - Timer setup: `gem_ptp_init_timer`, `gem_ptp_init_tsu`, `gem_ptp_clear_timer`.
  - DMA timestamp extraction: `gem_hw_timestamp`, `gem_ptp_rxstamp`, `gem_ptp_txstamp`.
  - Netdev-facing control: `gem_get_hwtst`, `gem_set_hwtst`, and one-step Sync control via `gem_ptp_set_one_step_sync`.
- Dependencies: PTP core, timestamping APIs, DMA memory ordering, and the core driver state in `struct macb`.
- Integration role:
  - Built only when `CONFIG_MACB_USE_HWSTAMP` is enabled.
  - Registered from `macb_main.c` through `gem_ptp_info` when runtime capabilities indicate TSU/PTP support.
  - Supplies both PHC registration and packet timestamp handling for TX/RX completion paths.
- Risks:
  - Timestamp seconds reconstruction is partial-width and relies on current TSU state for upper bits; rollover logic is delicate.
  - TSU register writes are not atomic, so locking and write ordering are critical.
  - `gem_set_hwtst()` supports only a subset of Linux timestamp filter modes and normalizes several requests to broader hardware modes.
- Study notes:
  - Pair this file with `macb_dma_ptp()`/`gem_has_ptp()` in `macb.h` and the TX/RX completion calls in `macb_main.c`.
  - The most important hardware constraint is that timestamp fields live in extended descriptors, so PTP is coupled to ring layout, not just TSU registers.
