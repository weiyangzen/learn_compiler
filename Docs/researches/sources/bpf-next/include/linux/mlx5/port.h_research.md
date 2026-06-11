# Research: sources/bpf-next/include/linux/mlx5/port.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/port.h`
- Purpose: public MLX5 port-management declarations for link capabilities, module IDs, and MTU/PTYS queries.
- Important symbols: module IDs (`SFP`, `QSFP`, `QSFP28`, `DSFP`), auto-negotiation status enum, EEPROM/I2C constants, `mlx5e_link_mode`, `mlx5e_ext_link_mode`, connector types, PTYS width flags, `MLX5E_PROT_MASK()`, and `MLX5_GET_ETH_PROTO()`.
- Dependencies: includes `<linux/mlx5/driver.h>` and expects MLX5 register helpers such as `MLX5_GET`.
- Integration role: bridges higher-level drivers to low-level port capability queries and port configuration commands, especially for Ethernet link mode decoding and Infiniband operational queries.
- Risks: the link-mode enums are ordinal indices used with bitmasks, so reordering would break protocol masks. `MLX5_GET_ETH_PROTO()` conditionally switches between extended and legacy field names; users must know which register view they queried.
- Study notes: treat the enums as firmware-defined catalog values, not arbitrary software enums. The function surface suggests read/modify operations are split between PTYS, IB port state, MTU, and VL hardware capabilities.
