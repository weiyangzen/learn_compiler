# Research: sources/bpf-next/drivers/thunderbolt/tb.c

Source group: `group-003370-88344d7786c5`
Grouped report: `Docs/researches/groups/group-003370-88344d7786c5_research.md`

## `sources/bpf-next/drivers/thunderbolt/tb.c`
- Purpose: software connection manager for the Thunderbolt domain. It handles topology discovery, hotplug, tunnel creation/destruction, DP/USB3/PCIe/XDomain orchestration, bandwidth accounting, asymmetric-link policy, and suspend/resume recovery.
- Important symbols/configuration:
  - Policy constants: `TB_TIMEOUT`, `TB_RELEASE_BW_TIMEOUT`, `TB_BW_ALLOC_RETRIES`, `TB_ASYM_MIN`, `TB_ASYM_THRESHOLD`, `MAX_GROUPS`, plus module param `asym_threshold`.
  - Private CM state: `struct tb_cm` with `tunnel_list`, `dp_resources`, hotplug gating, delayed removal work, and bandwidth groups.
  - Event work items reuse `struct tb_hotplug_event` for both plug/unplug and DP bandwidth-request handling.
  - Discovery/bring-up: `tb_start()`, `tb_scan_switch()`, `tb_scan_port()`, `tb_discover_tunnels()`, `tb_create_usb3_tunnels()`, `tb_add_dp_resources()`.
  - Bandwidth engine: `tb_available_bandwidth()`, `tb_consumed_usb3_pcie_bandwidth()`, `tb_consumed_dp_bandwidth()`, `tb_configure_asym()`, `tb_configure_sym()`, `tb_alloc_dp_bandwidth()`, group reserve/release/recalc helpers.
  - PM flows: `tb_suspend_noirq()`, `tb_resume_noirq()`, `tb_runtime_suspend()`, `tb_runtime_resume()`, `tb_complete()`.
- Dependencies/integration:
  - Sits above `switch.c`/`retimer.c` and uses their exported helpers for discovery, retimer scanning, link programming, CLx/TMU control, port configuration, and runtime PM.
  - Tunnel logic depends on external tunnel helpers (`tb_tunnel_*`) and XDomain services; this file mainly coordinates them under the domain lock.
  - `tb_cm_ops` binds the software CM into the generic domain object created by `tb_probe()`.
- Risks:
  - Hotplug and DP bandwidth requests are asynchronous workqueue-driven and race with runtime suspend/resume; `tcm->hotplug_active` is a key safety gate.
  - Bandwidth calculations mix actual tunnel consumption, shared USB3 reclaim, and per-group reserved bandwidth; correctness depends on path-direction logic and not double-counting first-hop USB3.
  - Asymmetric-link transitions temporarily disable CL states and require careful rollback; failure can leave links in a nonpreferred but still working state.
  - Suspend/resume recovery must distinguish boot-firmware tunnels from software-owned tunnels and reestablish topology without duplicating state.
- Study notes:
  - Read in this order: `tb_probe()`/`tb_start()` for setup, `tb_scan_port()` for discovery, `tb_tunnel_dp()` + `tb_alloc_dp_bandwidth()` for the most complex resource logic, then `tb_handle_hotplug()` and PM handlers.
  - The file treats DP tunnels specially because they drive bandwidth reservation, group semantics, TMU accuracy changes, redrive mode, and asym/sym link reconfiguration.
