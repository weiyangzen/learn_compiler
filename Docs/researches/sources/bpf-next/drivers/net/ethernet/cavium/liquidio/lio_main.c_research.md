# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_main.c

Source group: `group-002424-ff01da74e230`
Grouped report: `Docs/researches/groups/group-002424-ff01da74e230_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_main.c`

- Purpose: top-level driver lifecycle and netdev implementation. This file registers the PCI driver/module, initializes Octeon devices, loads firmware, sets up NIC interfaces, owns netdevice ops, transmit path, teardown, SR-IOV/devlink/VF management, watchdog handling, and PTP clock support.
- Important symbols/configuration:
  - Module params: `ddr_timeout`, `debug`, `fw_type`, `console_bitmask`.
  - `handshake[]` plus `first_stage`: two-phase module init synchronization across detected devices (`init` then firmware `started`).
  - `liquidio_probe()` / `liquidio_remove()` and `octeon_device_init()`: PCI/device state machine from BAR setup through queues, interrupts, firmware load, and dispatch registration.
  - `setup_nic_devices()` / `liquidio_init_nic_module()`: per-interface creation, firmware IF config negotiation, netdev allocation, feature setup, queue creation, ethtool hookup, registration, and devlink creation.
  - `lionetdevops`: exported network behavior, including `liquidio_open/stop`, `liquidio_xmit`, MTU/MAC/multicast/VLAN/VF operations, feature toggles, and hardware timestamping.
  - `liquidio_xmit()`: TX datapath, including IQ selection, checksum/TSO/VXLAN metadata, DMA mapping, scatter-gather descriptor usage, timestamped sends, queue-stop behavior, and stats updates.
  - `liquidio_watchdog()`: PF watchdog thread that watches a crash/stuck-core bitmask, logs core failures, disables VF links, and adjusts module refcounts for VF drivers.
  - PTP block: `oct_ptp_open()`, `liquidio_ptp_init()`, `liquidio_ptp_adjfine/adjtime/gettime/settime()`, plus RX/TX timestamp handling in `liquidio_push_packet()`/`handle_timestamp()`.
  - SR-IOV/devlink/VF control: `liquidio_enable_sriov()`, VF MAC/VLAN/spoofchk/trust/link-state setters, representor mode switching via `devlink` eswitch ops.
- Dependencies/configuration:
  - Pulls in almost every lower layer: Octeon device/queue/response/dispatch code, firmware image naming (`liquidio_image.h`), VF representor support, and chip-family setup helpers.
  - Firmware filenames are synthesized from `LIO_FW_*` macros and card name; `fw_type=auto` prefers preloaded firmware on CN23xx PF when available.
  - Netdev features are assembled from hardware capability assumptions in `setup_nic_devices()`, then filtered dynamically by `liquidio_fix_features()` and applied via control commands in `liquidio_set_features()`.
- Integration role:
  - This is the orchestration layer tying together PCI, firmware, queue transport, Linux netdev, ethtool, devlink, and SR-IOV.
  - `lio_core.c` supplies queue/NAPI/control helpers, while this file decides when they are created, opened, stopped, reset, or destroyed.
- Risks and study notes:
  - `load_firmware()` calls `release_firmware(fw)` on request failure even though `fw` is not initialized in this function; that lifetime pattern is suspicious.
  - `lio_wait_for_oq_pkts()` accumulates pending work in `pending_pkts` but returns `pkt_cnt`, which is reset to zero each loop; callers likely do not get the intended residual-packet signal.
  - In `liquidio_xmit()`, scatter-gather allocation from `lio->glist[q_idx]` is not obviously returned on DMA-map failure paths, so gather entries may leak from the software free list.
  - `setup_nic_devices()` programs default VF MACs for all `max_vfs`, not just currently allocated VFs; that is intentional-looking but worth understanding with SR-IOV policy code.
  - Firmware/device state transitions are explicit (`OCT_DEV_*`), and teardown in `octeon_destroy_resources()` is staged to mirror them; this state machine is the best anchor for deeper study.
