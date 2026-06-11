# Research: sources/bpf-next/drivers/vfio/pci/mlx5/cmd.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/mlx5/cmd.c`
Purpose: implements mlx5 VFIO migration and dirty-page tracking command path for mlx5 VFs, including VF capability discovery, suspend/resume/query/save/load flows, DMA-backed migration buffers, and firmware page-tracker bring-up/teardown. Important symbols: `mlx5vf_cmd_*` state commands, `mlx5vf_alloc/get/put/free_data_buffer`, async save path via `mlx5vf_save_callback`/`mlx5vf_mig_file_cleanup_cb`, and page-tracker objects (`create_tracker`, CQ/QP helpers, `mlx5vf_tracker_read_and_clear`). Dependencies/integration: tightly bound to mlx5 FW command macros/APIs (`MLX5_SET/GET`, `mlx5_cmd_exec*`, mkey/PD/CQ/QP helpers), VFIO migration state managed by `main.c`, and kernel DMA/page APIs. Risks/study notes: heavy lock/completion interplay around `state_mutex`, `save_comp`, `tracker_comp`, and detach handling; chunked stop-copy/pre-copy error recovery is subtle; tracker path mixes EQ events, CQ polling, DMA buffers, and object-change state, so failure cleanup ordering is a key study area.
