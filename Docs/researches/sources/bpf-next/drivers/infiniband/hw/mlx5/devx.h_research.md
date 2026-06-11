# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/devx.h

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/devx.h`
- Purpose: DEVX header exposing the core object wrapper and feature-gated entry points.
- Important symbols: `struct devx_obj` stores owning `mlx5_ib_dev`, encoded `obj_id`, synthesized destroy inbox, flags, and a union for indirect mkey/DCT/CQ-specific state; `MLX5_MAX_DESTROY_INBOX_SIZE_DW` sizes the embedded destroy buffer from `delete_fte_in`.
- Dependencies/config: gated by `CONFIG_INFINIBAND_USER_ACCESS`; stubs return `-EOPNOTSUPP` or no-op when user access is disabled.
- Integration role: shared state container between DEVX command paths and cleanup/event logic in `devx.c`.
- Risks: union content is flag-driven; callers must respect `flags` to interpret the stored state correctly.
- Study notes: embedded destroy mailbox is a key design choice, letting generic cleanup replay a prebuilt destroy command without reconstructing context later.
