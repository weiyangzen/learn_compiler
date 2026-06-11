# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum.c

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum.c`
- Purpose: main Mellanox Spectrum driver implementation for Spectrum 1/2/3/4 ASICs, covering device init/fini, port lifecycle, TX/RX paths, traps/events, LAG, VLAN/STP/PTP handling, devlink resources, and netdevice topology reactions.
- Important symbols/configuration:
  - Firmware/version constants and per-generation `mlxsw_fw_rev` / firmware filename macros.
  - Per-generation init tables: `mlxsw_sp1_init()`..`mlxsw_sp4_init()` populate ops pointers (`kvdl_ops`, `acl_tcam_ops`, `ptp_ops`, `router_ops`, etc.) before calling common `mlxsw_sp_init()`.
  - `mlxsw_sp_init()` is the main subsystem bring-up chain: base MAC, KVDL, PGT, LAG, FID core, policers, traps, buffers, span, switchdev, counters, AFA, IPv6 address table, NVE, ACL, router, PTP, notifier, dpipe, sampling table, then port creation.
  - `mlxsw_sp_port_create()/remove()` implement per-port provisioning/teardown: module mapping, SWID, netdev allocation, MTU/buffer/ETS/DCB/FID/qdisc/NVE/default VLAN/PTP/stats registration.
  - Netdevice integration is routed through `mlxsw_sp_netdevice_event()` and helpers that validate/reflect bridge, LAG, VLAN, OVS, macvlan, and vxlan topology changes.
  - `mlxsw_driver` instances (`mlxsw_sp1_driver`..`mlxsw_sp4_driver`) bind common callbacks into core and pair with PCI ID tables in module init/exit.
- Dependencies: dense coupling to mlxsw core/register/environment layers (`core.h`, `reg.h`, `core_env.h`, `trap.h`, `txheader.h`), plus many Spectrum-specific subsystems declared in `spectrum.h` and sibling C files.
- Integration role:
  - Acts as the top-level orchestrator connecting hardware register programming to Linux `net_device`, switchdev, devlink, TC offload, PTP, and notifier ecosystems.
  - Selects ASIC-generation-specific behavior via ops tables while preserving a common lifecycle.
  - Exposes reusable helpers used elsewhere, e.g. flow counters, VLAN creation, parsing depth changes, and lower-device resolution.
- Risks:
  - Error-unwind paths are long and subsystem ordering is critical; regressions here can leak hardware state or partially initialized software objects.
  - Many hardware programming helpers ignore rollback failures on cleanup paths, so recovery is best-effort.
  - Asynchronous work (`periodic_hw_stats`, port mapping events, PTP shaper work) interacts with unregister/remove flows and depends on cancellation discipline.
  - Resource validity checks are inconsistent: some features hard-fail when a resource is absent, others fall back or assume defaults.
  - LAG/bridge/VLAN/OVS validation logic is topology-sensitive and easy to regress because behavior is distributed across multiple notifier paths.
- Study notes:
  - Read in layers: common init/fini, port lifecycle, netdev notifier logic, then per-generation driver registration.
  - Port mapping events (`PMLPE`) only appear for Spectrum-2+ listener tables, which is one visible generation split.
  - Devlink resource registration and KVD sizing logic near the end tie directly back to `resources.h` and `spectrum*_kvdl.c`.
