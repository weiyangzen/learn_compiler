# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mr.c

Source group: `group-002552-11e7bfb0c786`
Grouped report: `Docs/researches/groups/group-002552-11e7bfb0c786_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mr.c`
- Purpose: memory-region / memory-window resource management for mlx4, covering MTT allocation, MPT lifecycle, firmware state transitions, and programming page translation entries.
- Important symbols: `mlx4_buddy_*()` manages MTT segments with a buddy allocator; `mlx4_mtt_init()/cleanup()/addr()` wrap MTT ranges; `mlx4_mr_alloc()/enable()/free()` drive MR creation and activation; `mlx4_mw_alloc()/enable()/free()` do the same for MWs; `mlx4_mr_hw_get_mpt()/write_mpt()/put_mpt()` expose direct MPT editing; `mlx4_write_mtt()` writes page lists either directly or through firmware mailboxes.
- Configuration/state: dual paths exist for native vs SR-IOV/multi-function mode via `mlx4_is_mfunc()`. Local mode manipulates driver tables (`mtt_table`, `dmpt_table`, `mpt_bitmap`); mfunc mode forwards reserve/map/free operations to firmware with `RES_*` opcodes.
- Dependencies: relies on `mlx4_cmd*()` mailbox commands, `mlx4_table_get/put/find/get_range`, bitmap/buddy state in `mlx4_priv(dev)->mr_table`, DMA sync helpers, endian conversions, and capability fields such as `num_mpts`, `num_mtts`, `mtt_entry_sz`, `reserved_mtts`.
- Integration role: this is the core allocator/programmer behind higher-level RDMA and Ethernet features needing memory registration. `profile.c` defines MPT/MTT capacity; callers elsewhere consume the exported MR/MTT APIs.
- Risks: heavy use of `u32` with `-1` sentinel values requires callers to preserve the convention; free paths assume balanced reserve/map sequencing; multi-function code can diverge from native table semantics; `mlx4_mr_free_reserved()` refuses teardown if hardware still has bound MWs; MPT writes depend on explicit `wmb()` ordering and `mlx4_SYNC_TPT()`.
- Study notes: track the resource chain as `MPT index reserve -> MTT range reserve -> write MTT pages -> SW2HW_MPT`; fast-register MRs are identified by `page_shift == 0`; `hw_index_to_key()` / `key_to_hw_index()` are central to the externally visible key format.
