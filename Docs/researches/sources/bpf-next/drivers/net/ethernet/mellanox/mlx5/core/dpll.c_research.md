# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/dpll.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/dpll.c`
- Purpose: auxiliary driver exposing SyncE-backed device timing state through the kernel DPLL subsystem.
- Key symbols: `struct mlx5_dpll`; hardware register helpers for `MSECQ` and `MSEES`; DPLL callbacks for lock status, mode, clock quality level, pin state, FFO; periodic notifier work; auxiliary driver probe/remove.
- Dependencies/integration: depends on Linux DPLL core, mlx5 auxiliary-device model, uplink-netdev blocking notifier, and SyncE-related firmware registers/capabilities. It registers one shared DPLL device and one pin keyed by firmware clock identity.
- Risks/study notes: state is polled every 500 ms rather than interrupt-driven; clock-quality mapping only accepts `network_option == 1` and a small set of SSM/enhanced-SSM combinations; probe forces SyncE admin status to free-running before registration and remove restores that state.
