# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.c`
- Purpose: provides access to PCI vendor-specific capability (VSC) gateway registers, including gateway locking, space selection, register/block reads, writes, and semaphore-space operations.
- Key symbols: bitfield macros (`MLX5_EXTRACT`, `MLX5_MERGE`), `mlx5_pci_vsc_init`, `mlx5_vsc_gw_lock/unlock`, `mlx5_vsc_gw_set_space`, `mlx5_vsc_gw_read_block_fast`, `mlx5_vsc_sem_set_space`.
- Dependencies/integration: uses PCI config-space accessors, `dev->vsc_addr`, `pci_cfg_access_lock`, and VSC register layout offsets encoded locally.
- Risks: callers must obey lock/unlock protocol; fast block read trusts monotonic `next_read_addr` and returns short progress count on failure; repeated polling uses sleep-based backoff and can still return `-EBUSY`.
- Study notes: this is low-level firmware/debug plumbing; “space” is a selected VSC subaddress domain, not PCI BAR space.
