# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ingress_ofld.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ingress_ofld.c`
Purpose: builds ingress ACLs for switchdev/offloads mode, mainly metadata stamping, optional prio-tag VLAN push, and explicit source-port drop rules. Important symbols are `esw_acl_ingress_ofld_setup()/cleanup()`, `mlx5_esw_acl_ingress_vport_metadata_update()`, drop-rule create/destroy entrypoints, and helpers around `modify_metadata`, `metadata_allmatch_grp`, `metadata_prio_tag_grp`, and `drop_grp`; dependencies are MLX5 capabilities, metadata helpers, `helper.h`, and `vport->ingress.offloads`. Integration role is offloads-mode ingress preprocessing used before broader FDB steering; risks are capability-sensitive table sizing/order, re-creation on metadata updates, and dual-mode behavior where the ACL may intentionally be skipped when neither metadata matching nor prio-tagging is needed.
