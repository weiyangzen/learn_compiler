# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/qos.c

Source group: `group-002000-0f51c209e0b2`
Grouped report: `Docs/researches/groups/group-002000-0f51c209e0b2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/qos.c`

Purpose: uverbs object plumbing for mlx5 packet-pacing QoS objects. It exposes allocation/destruction of packet-pacing entries backed by mlx5 rate-limit resources.

Important symbols/configuration:
- `pp_is_supported()`: enables the object tree only if general QoS, `packet_pacing`, and `packet_pacing_uid` caps are all present.
- `UVERBS_HANDLER(MLX5_IB_METHOD_PP_OBJ_ALLOC)`: validates DEVX context ownership, copies raw `set_pp_rate_limit_context`, parses `MLX5_IB_UAPI_PP_ALLOC_FLAGS_DEDICATED_INDEX`, chooses UID (`devx_uid` vs `MLX5_SHARED_RESOURCE_UID`), allocates via `mlx5_rl_add_rate_raw()`, and returns the hardware index.
- `pp_obj_cleanup()`: destroys the rate-limit entry with `mlx5_rl_remove_rate_raw()` and frees the wrapper object.
- UAPI declarations: `DECLARE_UVERBS_NAMED_METHOD`, `_DESTROY`, `DECLARE_UVERBS_NAMED_OBJECT`, and exported `mlx5_ib_qos_defs[]`.

Dependencies:
- RDMA named-uverbs infrastructure and mlx5 user ioctl headers.
- mlx5 QoS driver hooks `mlx5_rl_add_rate_raw()` / `mlx5_rl_remove_rate_raw()`.
- `mlx5_ib_ucontext` and DEVX-specific `devx_uid` state from `mlx5_ib.h`.

Integration role:
- This is a small control-plane module that registers a conditional uverbs object subtree for QoS packet-pacing state.
- It does not implement datapath logic; it mediates userspace-to-firmware resource allocation and object lifetime.

Risks:
- Allocation is intentionally restricted to DEVX contexts; callers without `devx_uid` get `-EINVAL`.
- The code copies a user-supplied raw context blob into fixed-size `rl_raw`; correctness depends on uverbs length validation and firmware interpreting the buffer safely.
- Cleanup assumes `uobject->object` is a valid `mlx5_ib_pp` with a live `index`; failures in mid-create must not leak partially initialized state.

Study notes:
- The main logic is concentrated in the alloc handler; the rest is uverbs schema declaration.
- The dedicated-vs-shared UID choice is the key semantic distinction to track when reading related userspace API definitions.
