# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/port.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/port.c`
Purpose: broad port/register access layer for mlx5 NIC/IB features. It centralizes `ACCESS_REG` transactions and exposes helpers for link state, MTU, module EEPROM, DCB/PFC/ETS, WoL, trust state, DSCP mapping, and link-mode translation.

Important symbols/configuration: `mlx5_access_reg()` is the generic mailbox wrapper; many helpers build typed register payloads with `MLX5_SET/GET`; large static tables `mlx5e_link_info` and `mlx5e_ext_link_info` map PTYS bits to speed/lane metadata; `mlx5_ptys_ext_supported()` chooses legacy vs extended Ethernet link modes.

Dependencies/integration: depends heavily on firmware register schema macros from `linux/mlx5/driver.h`, capability bits (`MLX5_CAP_*`), and exported symbols for upper network/ethtool/devlink layers.

Risks: a visible bug exists in `mlx5_query_mtppse()` because it reads `event_arm` and `event_generation_mode` from `in` instead of `out`, so returned values appear wrong after a successful query; many setters assume local port 1; EEPROM reads intentionally clamp cross-page reads and depend on module-ID-specific paging rules.

Study notes: this file mixes control-plane register programming with pure translation helpers; `mlx5_port_ptys2info()` and `mlx5_port_info2linkmodes()` are the key bridge from raw FW protocol bits to Linux-visible link speed/mode concepts.
