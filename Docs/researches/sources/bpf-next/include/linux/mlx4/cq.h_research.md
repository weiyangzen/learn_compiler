# Research: sources/bpf-next/include/linux/mlx4/cq.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx4/cq.h`
Purpose: `mlx4` completion-queue layout and CQ doorbell helpers.

Important symbols/configuration:
- Hardware CQE structs: `mlx4_cqe`, `mlx4_err_cqe`, `mlx4_ts_cqe`.
- Bit definitions for CQE ownership, opcode, status/syndromes, VLAN/tunnel flags, and moderation limits.
- Inline helpers `mlx4_cq_arm()` and `mlx4_cq_set_ci()` update doorbell records and MMIO doorbells.
- Prototypes for `mlx4_cq_modify()` and `mlx4_cq_resize()`.

Dependencies: `mlx4/device.h` for `struct mlx4_cq`, `mlx4/doorbell.h` for 64-bit doorbell writes, endian types, and Ethernet constants.

Integration role: sits on the hot path of interrupt moderation and completion consumption. The inline arm/set-ci helpers are performance-sensitive MMIO primitives.

Risks:
- `mlx4_cq_arm()` relies on correct memory ordering: host memory DB write before PCI MMIO, enforced by `wmb()`.
- CQE field packing is hardware ABI; misinterpreting `owner_sr_opcode` or status bits will corrupt completion handling.
- Doorbell writes require correct locking on 32-bit systems through the passed `doorbell_lock`.

Study notes: the CQE structs are concise but dense. Mapping each field to a firmware/HCA manual is usually necessary when debugging low-level receive or error-completion issues.
