# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_port.h

Source group: `group-002549-4ff0e3bad823`
Grouped report: `Docs/researches/groups/group-002549-4ff0e3bad823_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_port.h`
Purpose: ABI/header definitions shared by port-control code: VLAN filter mailbox format, link-mode enums, query-port response layout, and the large Ethernet statistics mailbox layout.

Important symbols/config:
- `struct mlx4_set_vlan_fltr_mbox` defines the 128-entry VLAN filter bitmap mailbox.
- `enum mlx4_link_mode` and `MLX4_PROT_MASK()` are the protocol-bit namespace used by PTYS/ethtool translation.
- `struct mlx4_en_query_port_context` describes the firmware response parsed by `mlx4_en_QUERY_PORT()`.
- `struct mlx4_en_stat_out_mbox` is the hardware statistics mailbox schema, including per-priority RX/TX, octet, pause/error, and VLAN/non-VLAN counters.

Dependencies/integration:
- Consumed by `en_port.c` and referenced indirectly by ethtool/PTYS logic elsewhere.
- This header is ABI-critical: it mirrors firmware mailbox memory layouts, not just internal software state.

Risks:
- Field order, widths, and packing semantics must stay exact; even small edits can break command decoding without compiler-visible errors.
- The stats mailbox is very large and repetitive, which invites copy/paste mistakes and makes review of individual counter mappings harder.

Study notes:
- Treat this as a firmware interface contract, not a normal internal header.
- The presence of `novlan` and `loopbk` variants explains later stat aggregation choices in `mlx4_en_DUMP_ETH_STATS()`.
