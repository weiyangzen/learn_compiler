# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eq.c

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eq.c`
- Purpose: core event queue management for mlx5. Creates/destroys async and completion EQs, binds them to IRQs, dispatches CQ completion events and async events, and exposes generic EQ APIs to other mlx5 consumers.
- Important symbols/configuration:
  - `struct mlx5_eq_table`: owns async EQs, completion EQ xarrays, notifier heads, IRQ table, optional `cpu_rmap`.
  - Poll budget/constants: `MLX5_EQ_POLLING_BUDGET`, EQ owner/state definitions.
  - Completion path: `mlx5_eq_comp_int()`, `mlx5_eq_add_cq()/del_cq()`, `mlx5_comp_eqn_get()`.
  - Async path: `mlx5_eq_async_int()`, `create_async_eqs()`, `gather_async_events_mask()`, notifier registration helpers.
  - Generic lifecycle: `mlx5_eq_table_init/create/destroy/cleanup()`, `mlx5_eq_enable()/disable()`, `mlx5_eq_create_generic()/destroy_generic()`.
- Dependencies:
  - IRQ infrastructure, devlink params for EQ sizes, radix tree/xarray, notifier chains, PCI IRQ vectors, mlx5 command interface (`CREATE_EQ`/`DESTROY_EQ`), optional RFS CPU rmap.
  - Consumed by Ethernet CQ handling and other mlx5 subsystems.
- Integration role:
  - Provides the interrupt/event backbone under CQ polling, command events, page requests, general device notifications, and per-vector completion routing.
  - Couples driver-visible CQs to EQ entries via `mlx5_eq_cq_get()` and notifier callbacks.
- Risks:
  - Low-level command/IRQ/resource management; failures can strand interrupts or event delivery.
  - Concurrency is subtle: RCU lookup for CQs, spinlocks for async EQ recovery, xarray/mutex protection for completion EQ creation.
  - Behavior varies for PF vs SF, Ethernet-disabled mode, and capability bits that shape async masks and vector counts.
- Study notes:
  - Separate “async EQs” from “completion EQs”; they have different ownership, IRQ sharing, and dispatch style.
  - `create_map_eq()` is the hardware-facing center: buffer allocation, PAS setup, command submission, EQ number/IRQ wiring.
