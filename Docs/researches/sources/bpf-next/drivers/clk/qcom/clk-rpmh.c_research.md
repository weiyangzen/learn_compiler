# Research: sources/bpf-next/drivers/clk/qcom/clk-rpmh.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-rpmh.c`
Purpose: RPMh-era Qualcomm clock driver. It manages clocks backed by RPMh ARC/VRM resources and BCM resources, translating clock enable/rate requests into `rpmh_write()` / `rpmh_write_async()` TCS commands.

Important symbols/configuration:
- `struct clk_rpmh` stores resource name/address, fixed divider, on-value, state bitmasks, last-sent aggregate state, rate conversion `unit`, device pointer, and peer link.
- Macros `DEFINE_CLK_RPMH_ARC`, `DEFINE_CLK_RPMH_VRM`, `DEFINE_CLK_RPMH_BCM` generate large numbers of static clocks. ARC/VRM clocks come in normal + `_ao` sibling pairs with different valid state masks.
- `clk_rpmh_aggregate_state_send_command()` and `clk_rpmh_send_aggregate_command()` are the core: they merge local and peer state and only emit writes when a sleep/wake/active bit changes.
- BCM clocks use a distinct path: `clk_rpmh_bcm_set_rate()` stores vote magnitude in `aggr_state`, converts to `BCM_TCS_CMD(...)`, and only uses active-only RPMh state.
- Probe resolves `res_addr` and auxiliary conversion data from command DB via `cmd_db_read_addr()` / `cmd_db_read_aux_data()`.

Dependencies/integration:
- Depends on RPMh, TCS, command DB, and DT binding indices from `qcom,rpmh.h`.
- Large per-platform `clk_hw *` arrays define the ABI between DT clock IDs and concrete clocks.
- `clka_optional` lets some platforms silently drop missing `"clka*"` resources from cmd-db instead of failing probe.

Risks:
- Mutable static clock objects are shared across descriptors; runtime fields (`dev`, `res_addr`, `unit`, state caches) are written at probe.
- Optional handling only checks resource names starting with `"clka"`; other missing resources are fatal.
- BCM `unit` is only set if aux-data size matches `struct bcm_db`; otherwise rate math may run with zero/default unit depending on consumer behavior.
- `clk_rpmh_unprepare()` ignores the return path from `clk_rpmh_aggregate_state_send_command()`.

Study notes:
- This driver splits cleanly into two models: boolean state clocks (ARC/VRM) and bandwidth-style vote clocks (BCM).
- Command DB lookup is the key integration point; the static definitions are incomplete until probe patches in real RPMh addresses.
