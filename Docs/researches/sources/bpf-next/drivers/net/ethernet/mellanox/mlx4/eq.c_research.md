# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/eq.c

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/eq.c`
- Purpose: Event Queue management for mlx4 core, including EQ allocation, interrupt delivery, async event dispatch, SR-IOV slave event forwarding, and MSI-X vector assignment.
- Important symbols/configuration: `get_async_ev_mask`; `eq_set_ci`; `get_eqe`/`next_eqe_sw`; `mlx4_eq_int`; `mlx4_create_eq`/`mlx4_free_eq`; `mlx4_init_eq_table`/`mlx4_cleanup_eq_table`; `mlx4_assign_eq`; `MLX4_NUM_ASYNC_EQE`, `MLX4_NUM_SPARE_EQE`, `MLX4_EQ_ENTRY_SIZE`; owner/state flag macros; `MLX4_EVENT_TYPE_*` switch handling.
- Dependencies: IRQ APIs, DMA coherent allocation, mlx4 command layer (`MAP_EQ`, `SW2HW_EQ`, `HW2SW_EQ`), bitmap/MTT helpers, CPU affinity and RFS acceleration hooks, and virtualization state from `mlx4_priv`.
- Integration role: Central interrupt/event demultiplexer for completions, errors, port state changes, command completions, comm-channel activity, FLR, and recoverable warnings. It also exposes EQ vector allocation utilities used by upper mlx4 users.
- Risks: The master/slave event forwarding logic rewrites ports and routes events by resource ownership; mistakes here affect SR-IOV isolation. Ownership-bit XOR logic and EQE stride handling are hardware-format-sensitive. Cleanup order matters: IRQ synchronization, tasklet disable, MTT teardown, and UAR unmap must stay aligned.
- Study notes: The big `mlx4_eq_int()` switch is the control-plane hub. For comprehension, separate it into completion events, resource-owner-forwarded events, port events, and virtualization-only events. The `set_and_calc_slave_port_state()` state machine is important for IB slave notification semantics.
