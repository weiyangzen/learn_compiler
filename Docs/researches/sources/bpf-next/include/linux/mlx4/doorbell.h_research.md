# Research: sources/bpf-next/include/linux/mlx4/doorbell.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx4/doorbell.h`
Purpose: low-level `mlx4` doorbell write abstraction, including 32-bit locking differences.

Important symbols/configuration:
- Doorbell offsets: `MLX4_SEND_DOORBELL`, `MLX4_CQ_DOORBELL`.
- Architecture-dependent macros to declare/init/get a doorbell lock.
- `mlx4_write64()` performs atomic 64-bit MMIO on 64-bit systems or a lock-protected pair of 32-bit writes on 32-bit systems.

Dependencies: `linux/io.h`, endian types, and optional `spinlock_t` from users of the API.

Integration role: shared by CQ/QP send/arm paths that need ordered 64-bit doorbell writes to the HCA.

Risks:
- Correctness on 32-bit depends on callers actually passing the shared doorbell lock returned by the macros.
- The implementation uses raw MMIO writes directly; ordering and serialization are the caller’s responsibility beyond the local lock.

Study notes: this header is small but performance-critical. It explains why higher-level `mlx4` helpers thread a `doorbell_lock` through their interfaces.
