# Research: sources/bpf-next/include/linux/mlx4/srq.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx4/srq.h`
Purpose: minimal SRQ-specific companion header for `mlx4`.

Important symbols:
- `struct mlx4_wqe_srq_next_seg` defines the linked-list next pointer format in SRQ WQEs.
- `mlx4_srq_lookup()` returns an SRQ object by SRQN.

Dependencies/integration: relies on `struct mlx4_dev`/`struct mlx4_srq` from broader `mlx4` headers. It is a thin specialization rather than a standalone interface.

Risks: hardware layout struct has almost no self-description beyond field names; users must preserve exact format.

Study notes: this header is intentionally tiny because most SRQ resource management lives in `mlx4/device.h`.
