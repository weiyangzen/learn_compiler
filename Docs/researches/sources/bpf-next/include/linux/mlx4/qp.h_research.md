# Research: sources/bpf-next/include/linux/mlx4/qp.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx4/qp.h`
Purpose: `mlx4` queue-pair state machine, context layout, WQE segment definitions, RSS context, and QP manipulation APIs.

Important symbols/configuration:
- QP optional-parameter masks, states, transport types, path-migration states, and various control bits.
- RSS definitions and `struct mlx4_rss_context`.
- Address-path structs `mlx4_qp_path` and huge hardware context structs `mlx4_qp_context` / `mlx4_update_qp_context`.
- WQE segment structs for control, datagram, LSO, bind/FMR/local invalidation, remote address, atomic, data, and inline payload.
- Update-attribute enums and `struct mlx4_update_qp_params`.
- APIs: lookup, update, modify, query, ready transition, remove, entropy calculation, refcount put.

Dependencies: `mlx4/device.h`, Ethernet constants, endian types. This header is tightly coupled to firmware QP context layout.

Integration role:
- Defines the exact in-memory command payloads used to create/modify QPs.
- Encodes send/receive work request segment layouts used by upper layers and low-level posting code.
- Supports Ethernet-specific features such as VLAN control, RSS, source checks, rate limiting, and QoS vport metadata.

Risks:
- Packed bit semantics are dense: several bits are reused depending on transport or opcode context.
- Context fields are exact hardware ABI, so padding/endian mistakes are fatal.
- `MLX4_WQE_CTRL_*` includes overlapping numeric values used in different contexts; readers must interpret them relative to segment/opcode.
- Many update masks are offset from bit 32, reflecting firmware protocol rather than C-idiomatic style.

Study notes: if studying data path mechanics, this is one of the most important `mlx4` headers. Trace from `mlx4_qp_context` to WQE segment structs to completion handling.
