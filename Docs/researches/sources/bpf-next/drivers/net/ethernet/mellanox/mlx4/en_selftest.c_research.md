# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_selftest.c

Source group: `group-002549-4ff0e3bad823`
Grouped report: `Docs/researches/groups/group-002549-4ff0e3bad823_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_selftest.c`
Purpose: implements the ethtool self-test backend for interrupts, link, speed, register health, and loopback.

Important symbols/config:
- `mlx4_en_test_registers()` issues `MLX4_CMD_HW_HEALTH_CHECK`.
- `mlx4_en_test_loopback_xmit()` crafts a small ARP-typed frame with a deterministic payload; RX-side validation is performed by `validate_loopback()` in `en_rx.c`.
- `mlx4_en_test_loopback()` enables `priv->validate_loopback`, updates loopback state, transmits the probe, polls for completion, then restores state.
- `mlx4_en_test_interrupts()` checks async interrupt handling and, when possible, each RX completion vector.
- `mlx4_en_ex_selftest()` orchestrates online/offline tests and sets `ETH_TEST_FL_FAILED` if any slot fails.

Dependencies/integration:
- Uses `mlx4_en_QUERY_PORT()` for link/speed tests and `mlx4_en_update_loopback_state()` to reprogram runtime loopback behavior.
- Hooked into ethtool through `mlx4_en_self_test()` in `en_ethtool.c`.

Risks:
- Offline testing is intrusive: it toggles carrier state and sleeps, and loopback testing is only attempted when MTU and firmware capability permit it.
- Loopback success depends on the RX path’s validation branch and work already configured by normal port bring-up.
- Interrupt testing differs in MSI-X vs non-MSI-X and slave vs non-slave configurations, so coverage is capability-dependent.

Study notes:
- The selftest path reuses production datapath/state machinery rather than a separate diagnostic transport.
- The visible test-name ordering must stay aligned with `mlx4_en_test_names` and the result buffer layout.
