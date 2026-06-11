# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw.c

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw.c`
- Purpose: Firmware command marshalling and capability/configuration layer for mlx4, including device/port/function queries, HCA init/query/close, SR-IOV wrappers, register access, QoS exposure gating, and misc firmware utilities.
- Important symbols/configuration: `MLX4_GET`/`MLX4_PUT` endian-aware mailbox helpers; module param `enable_qos`; `mlx4_QUERY_DEV_CAP`, `QUERY_PORT`, `QUERY_FUNC`, `QUERY_FUNC_CAP`, `QUERY_FW`, `INIT_HCA`, `QUERY_HCA`, `INIT_PORT`, `CLOSE_PORT`, `CONFIG_DEV`, `ACCESS_REG`, `mlx4_opreq_action`; many hard-coded mailbox offsets define the firmware ABI surface.
- Dependencies: mlx4 command mailbox API, capability/state structs from `fw.h`, ICM iteration from `icm.h`, Linux ethernet helpers, and virtualization/resource-management state in `mlx4_priv`.
- Integration role: This is the primary bridge from driver logic to firmware ABI. It discovers hardware limits, programs HCA layout and steering mode, sanitizes capabilities exposed to guests, manages port lifecycle, configures VXLAN/RoCEv2/QoS-related knobs, and services required-op callbacks from firmware.
- Risks: Offset-based mailbox decoding is brittle and tightly coupled to FW revision. Many paths rewrite or suppress capabilities for VFs (`QUERY_*_wrapper` functions); mismatches here can break guest ABI or expose unsupported features. Endianness and bitfield composition are pervasive. `mlx4_opreq_action()` depends on firmware-driven control flow and steering mode constraints.
- Study notes: Read this file in layers: capability discovery (`QUERY_*`), initialization (`INIT_HCA`/`INIT_PORT`), virtualization wrappers, then misc config (`CONFIG_DEV`, `ACCESS_REG`, MAD demux). The VF wrappers are especially important because they deliberately mask features like BlueFlame, timestamping, RoCE, QCN, and rate limiting.
