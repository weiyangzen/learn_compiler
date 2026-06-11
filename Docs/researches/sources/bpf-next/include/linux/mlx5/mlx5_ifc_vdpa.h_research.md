# Research: sources/bpf-next/include/linux/mlx5/mlx5_ifc_vdpa.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/mlx5_ifc_vdpa.h`
- Purpose: PRM layout for MLX5 vDPA/virtio queue objects and queue counters.
- Important symbols: queue event mode enums, split/packed virtio queue type enums and capability masks, `mlx5_ifc_virtio_q_bits`, `mlx5_ifc_virtio_net_q_object_bits`, modify-mask constants such as `MLX5_VIRTQ_MODIFY_MASK_*`, object states, and `mlx5_ifc_virtio_q_counters_bits`.
- Configuration/ABI details: `modify_field_select[0x40]` and the 64-bit `MLX5_VIRTQ_MODIFY_MASK_*` values are the key update protocol. Queue feature bits are split across `queue_feature_bit_mask_12_3` and `queue_feature_bit_mask_2_0`, which is easy to mishandle.
- Dependencies: depends on `BIT()`, `u64`, and general-object command header structs defined elsewhere (`mlx5_ifc_general_obj_*`). This file is an extension of the generic MLX5 object-command framework.
- Integration role: used to create/query/modify/destroy virtio net queue objects, represent virtio descriptor ring addresses and mkeys, configure dirty-page logging, and expose hardware queue counters for telemetry/debugging.
- Risks: the header is layout-critical and mixes queue transport state, memory registration IDs/offsets, dirty bitmap state, and feature negotiation fields. Bugs here are likely silent firmware command failures or guest I/O corruption.
- Study notes: focus on how `event_qpn_or_msix`, `full_emulation`, `virtio_version_1_0`, descriptor addresses, and dirty bitmap fields are populated. The `NONE = 0xffffffff` sentinel is explicitly out-of-band and meant for software-side state tracking.
