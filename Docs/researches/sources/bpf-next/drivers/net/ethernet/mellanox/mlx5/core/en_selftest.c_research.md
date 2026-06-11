# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_selftest.c

Source group: `group-002562-412f2ee692cb`
Grouped report: `Docs/researches/groups/group-002562-412f2ee692cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_selftest.c`
- Purpose: implements ethtool self-tests for mlx5e NICs: link state, link speed, device health, and optional IPv4/UDP loopback.
- Important symbols/configuration:
  - Test registry: `struct mlx5e_st`, `mlx5e_sts[]`, `MLX5E_ST_NUM`.
  - Simple tests: `mlx5e_test_health_info`, `mlx5e_test_link_state`, `mlx5e_test_link_speed`.
  - Loopback packet format: `struct mlx5ehdr`, `MLX5E_TEST_PKT_SIZE`, `MLX5E_TEST_MAGIC`, `mlx5e_test_get_udp_skb()`.
  - Loopback runtime state: `struct mlx5e_lbt_priv`, `mlx5e_test_loopback_setup/cleanup/validate`, `mlx5e_test_loopback()`.
  - Conditional gating: `#ifdef CONFIG_INET`, `mlx5e_cond_loopback()`.
- Dependencies:
  - ethtool self-test plumbing and `net_device` APIs.
  - mlx5 port/vport helpers: `mlx5_query_vport_state`, `mlx5e_port_linkspeed`, `mlx5_nic_vport_query/update_local_lb`, `mlx5e_modify_tirs_lb`.
  - Packet receive tap via `packet_type` / `dev_add_pack`, TX via `dev_queue_xmit`.
- Integration role:
  - `mlx5e_self_test()` runs under `priv->state_lock`, fills the caller’s result buffer in enabled-test order, and sets `ETH_TEST_FL_FAILED` if any result is nonzero.
  - `mlx5e_self_test_fill_strings()` and `mlx5e_self_test_num()` keep the exposed test-name list aligned with runtime-available tests.
- Risks:
  - Loopback is skipped in switchdev or subfunction contexts (`mlx5e_cond_loopback()`), so callers must not assume a fixed test count.
  - The wait path uses a fixed 200 ms timeout; slow environments may report false failure.
  - `mlx5e_self_test()` holds `state_lock` while invoking tests, including the loopback transmit/wait sequence; anything needing that lock concurrently will serialize behind it.
  - Validation is intentionally narrow: IPv4, UDP port 9, destination MAC equals local device, and magic marker; it does not prove broader datapath correctness.
- Study notes:
  - The loopback path temporarily enables local loopback and TIR loopback steering, injects one crafted skb, and matches it through a packet tap.
  - Result convention is Linux ethtool-style: `0` success, nonzero/failure code otherwise.
