# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/lgcy.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/lgcy.h`
Purpose: exports legacy ACL setup/cleanup APIs for ingress and egress. It depends only on `eswitch.h` and serves as the public header consumed by `legacy.c`; study note is that it intentionally exposes lifecycle functions only, keeping table/group details private to the C files.
