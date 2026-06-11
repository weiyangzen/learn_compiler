# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cxgb2.c

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cxgb2.c`
- Purpose: top-level Chelsio T1/T2 PCI Ethernet driver glue. It binds PCI probe/remove to per-port `net_device` creation, wires shared adapter state to Linux netdev/NAPI/ethtool, and manages card bring-up/teardown, link reporting, stats polling, and T1B clock/powersave control.
- Important symbols/configuration: module params `dflt_msg_enable`, `t1powersave`, `disable_msi`; lifecycle functions `cxgb_up()`, `cxgb_down()`, `cxgb_open()`, `cxgb_close()`; ethtool ops in `t1_ethtool_ops`; netdev ops in `cxgb_netdev_ops`; periodic MAC stats work in `mac_stats_task`; T1B clock reprogramming via `bit_bang()` and `t1_clock()`.
- Dependencies/integration: depends on MAC/PHY/SGE/TP/ESPI abstractions from `gmac.h`, `cphy.h`, `sge.h`, `tp.h`, `espi.h`, and register definitions from `regs.h`/`elmer0.h`. `init_one()` allocates one shared `struct adapter` across all ports, initializes hardware/software modules, registers ports individually, and leaves per-port MAC/PHY implementations to lower layers.
- Risks/study notes: shared adapter state means open/close/NAPI/IRQ ordering matters across ports; stats update uses delayed work plus `work_lock`/memory barriers for shutdown synchronization; `get_stats()` exposes a fixed stats string table but only appends ESPI counters when `adapter->espi` exists; T1B clocking path is hardware-specific, delay-heavy, and guarded only by `tpi_lock`.
