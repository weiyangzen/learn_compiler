# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_main.c

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_main.c`
Main eHEA netdev driver: module params, probe/remove, port lifecycle, RX/TX fast paths, interrupt/NAPI handling, DLPAR memory hooks, sysfs controls, and reset/crash flows.

- Purpose: owns almost all runtime orchestration for adapters, ports, queues, SKB rings, multicast/promisc/VLAN control, and recovery.
- Important symbols/config:
  - Module params: `rq1_entries`, `rq2_entries`, `rq3_entries`, `sq_entries`, `use_mcs`, `prop_carrier_state`, `msg_level`.
  - Platform binding: `ehea_driver`, OF match tables for `"IBM,lhea"` and `"IBM,lhea-ethernet"`.
  - Netdev ops: `ehea_open/stop/start_xmit/get_stats64/set_rx_mode/...`.
  - Recovery/memory hooks: `ehea_reset_port`, `ehea_rereg_mrs`, reboot/memory notifiers, crash cleanup arrays.
- Dependencies: Linux net/core, OF/platform, IBM ebus IRQ APIs, hypervisor call wrappers from `ehea_phyp.*`, queue/MR helpers from `ehea_qmr.*`.
- Integration role: central control plane joining firmware resource management, queue plumbing, Linux netdev registration, and hotplug/memory-notifier behavior.
- Risks:
  - `ehea_port_res_setup()` has a second loop `for (i = def_qps; i < def_qps; i++)`, so the “small_rx” path is dead code.
  - `sscanf(buf, "%d", &logical_port_id)` in sysfs store handlers ignores parse failure.
  - Carrier and reset behavior is spread across async work, tasklets, IRQs, and notifiers; lock/ordering bugs would be easy here.
  - RX refill and queue-stop logic depend heavily on ring sizes being mask-friendly and on `ehea_map_vaddr()` never failing unexpectedly.
- Study notes: the driver distinguishes three receive queues (`RQ1` low-latency inline, `RQ2` 2K buffers, `RQ3` jumbo) and two TX encodings (small immediate `SWQE3`, larger descriptor-based `SWQE2`).
