# Research: sources/bpf-next/include/rdma/ib_ucaps.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_ucaps.h`
Purpose: user capability token/capability-index interface for RDMA user access, with 2025 NVIDIA additions focused on mlx5 control scopes. Important symbols: `UCAP_ENABLED()`, enum `rdma_user_cap` (`RDMA_UCAP_MLX5_CTRL_LOCAL`, `RDMA_UCAP_MLX5_CTRL_OTHER_VHCA`), `ib_get_ucaps()`, `ib_cleanup_ucaps()`, and config-gated create/remove helpers with `-EOPNOTSUPP` stubs when `CONFIG_INFINIBAND_USER_ACCESS` is off. Dependencies/integration: tied to user-access enablement and likely fd-backed capability distribution. Risks are capability indexing stability and conditional compilation changing behavior from runtime support to compile-time stub; study note: small header, but it defines a security/capability surface rather than just convenience helpers.
