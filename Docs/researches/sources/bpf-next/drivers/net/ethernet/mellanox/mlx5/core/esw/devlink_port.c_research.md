# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/devlink_port.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/devlink_port.c`
Purpose: initializes, attributes, registers, and unregisters eswitch devlink ports for PF/VF/SF/adjacent vports. Important symbols are `mlx5_esw_offloads_pf_vf_devlink_port_init()`, SF counterparts, `mlx5_esw_offloads_devlink_port_register()/unregister()`, resource registration for PF `max_SFs`, and helpers that derive PCI PF/VF/SF attrs including adjacent-vport remapping via `vport->adj_info`; dependencies are devlink core APIs, mlx5 devlink helpers, eswitch vport classification, and PCI/devfn info. Integration role is control-plane exposure of eswitch ports to devlink; risks are around correct port-identity encoding for adjacent VFs and the split lifecycle between “init attrs” and “register with ops”.
