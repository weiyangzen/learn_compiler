# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/pd.c

Source group: `group-002552-11e7bfb0c786`
Grouped report: `Docs/researches/groups/group-002552-11e7bfb0c786_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/pd.c`
- Purpose: allocates protection domains, XRCDs, UARs, and BlueFlame slots/pages.
- Important symbols: `mlx4_pd_alloc/free()`, `mlx4_xrcd_alloc/free()`, `mlx4_uar_alloc/free()`, `mlx4_bf_alloc/free()`, and table setup/cleanup via `mlx4_init_*_table()`.
- Configuration/state: PD/XRCD/UAR allocation is bitmap-based. `MLX4_NUM_RESERVED_UARS` protects a minimum pool for BF use. SR-IOV paths again switch to firmware resource commands for XRCD handling.
- Dependencies: `mlx4_bitmap_*`, PCI BAR 2 geometry via `pci_resource_len/start`, write-combining mappings through `io_mapping_map_wc()`, CPU mappings with `ioremap()`, and per-device locks/lists in `mlx4_priv`.
- Integration role: provides foundational identifiers and MMIO windows required by queue pairs, doorbells, BF posting, and isolation domains across the driver.
- Risks: BF allocation depends on `bf_list` and `free_bf_bmap` staying consistent under `bf_mutex`; failures in staged UAR/BF setup rely on careful unwind labels; slave UAR PFN calculation wraps by BAR length, so BAR sizing and firmware-reported `uar_page_size` must match.
- Study notes: BF allocation reuses a UAR until all BF registers in that page are consumed, then removes it from the free list; when the last BF slot is freed, the code tears down both WC and regular mappings and releases the UAR bitmap slot.
