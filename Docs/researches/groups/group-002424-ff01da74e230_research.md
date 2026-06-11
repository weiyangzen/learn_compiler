## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_core.c`

- Purpose: core runtime support for the LiquidIO NIC datapath and control plane. This file owns gather-list allocation, RX/TX queue bring-up, NAPI poll/interrupt bridging, firmware control-command completions, MTU changes, periodic stats polling, and PF-only speed/FEC helpers.
- Important symbols:
  - `lio_setup_glists()` / `lio_delete_glists()`: allocate/free per-IQ scatter-gather descriptor pools backed by coherent DMA memory plus software free lists.
  - `liquidio_set_feature()`: generic firmware control command wrapper used by higher layers for LRO, VLAN filtering, verbosity, checksum toggles, queue count, etc.
  - `octeon_report_sent_bytes_to_bql()`, `octeon_report_tx_completion_to_bql()`, `octeon_update_tx_completion_counters()`: bridge LiquidIO completions into Linux BQL accounting.
  - `liquidio_link_ctrl_cmd_completion()`: decodes firmware control-command completions and turns them into kernel logs/state updates.
  - `setup_rx_oom_poll_fn()` / `cleanup_rx_oom_poll_fn()` / `octnet_poll_check_rxq_oom_status()`: delayed-work recovery path for RX descriptor refill OOM conditions.
  - `liquidio_napi_poll()`, `liquidio_napi_drv_callback()`, `liquidio_push_packet()`: RX fast path from DROQ packets into `skb`, checksum/hash/VLAN/PTP annotation, GRO handoff, and TX flush/wakeup.
  - `liquidio_setup_io_queues()`, `octeon_setup_interrupt()`: runtime queue and interrupt provisioning for CN23xx PF/VF and older MSI/MSI-X/legacy paths.
  - `lio_fetch_stats()`, `liquidio_get_speed()/set_speed()`, `liquidio_get_fec()/set_fec()`: periodic firmware stats and PF-only 25G management knobs via soft commands.
- Dependencies/configuration:
  - Relies on Octeon queue/device abstractions from `octeon_droq.h`, `octeon_iq.h`, `octeon_device.h`, `octeon_nic.h`, plus firmware command/response layouts from `liquidio_common.h`.
  - Queue sizes and descriptor sizes come from `octeon_get_conf()` macros such as `CFG_GET_NUM_RX_DESCS_NIC_IF()` and `CFG_GET_NUM_TX_DESCS_NIC_IF()`.
  - Uses Linux networking primitives heavily: NAPI, GRO, BQL, VLAN accel, PTP RX timestamps, workqueues, MSI-X request/free paths.
- Integration role:
  - Sits between `lio_main.c` lifecycle code and lower Octeon transport code: `lio_main.c` creates devices and calls `liquidio_setup_io_queues()`, while ethtool/main call feature/speed/FEC helpers here.
  - The RX path is firmware-format-aware: it interprets `union octeon_rh` metadata, strips hardware headers, applies checksum/hash/VLAN/timestamp semantics, then hands packets to the kernel stack.
- Risks and study notes:
  - `cleanup_rx_oom_poll_fn()` iterates `q_no = 0..oct->num_oqs-1`, while setup indexes workqueues by `lio->linfo.rxpciq[q].s.q_no`; if queue numbers are sparse/non-identity, teardown may miss or mismatch workqueues.
  - Several soft-command helpers return early on timeout/error after `wait_for_sc_completion_timeout()` without obviously finalizing/freeing the command in this file; ownership likely depends on the broader soft-command framework and is worth tracing.
  - `liquidio_setup_io_queues()` and some helpers return `1` on failure instead of standard negative errno, so callers must treat nonzero generically.
  - `liquidio_push_packet()` has a lot of firmware-header coupling: `r_dh_off`, timestamp placement, and hash placement are all ABI-sensitive and should be studied together with the receive header definition.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_ethtool.c`

- Purpose: ethtool control surface for LiquidIO PF/VF devices. This file exposes link settings, channels/ring counts, pause/coalesce/FEC controls, EEPROM text, register dumps, stats strings, stats collection, and physical-ID LED handling.
- Important symbols:
  - `lio_get_link_ksettings()` / `lio_set_link_ksettings()`: translate firmware/link-state fields into ethtool capabilities, including special 10G/25G and FEC handling for CN2350/CN2360 subsystems.
  - `lio_ethtool_get_channels()` / `lio_ethtool_set_channels()`: query and reconfigure combined queue counts, delegating heavy reset work to `lio_reset_queues()`.
  - `lio_ethtool_get_ringparam()` / `lio_ethtool_set_ringparam()`: expose and change descriptor counts, again via full queue reset/rebuild.
  - `lio_reset_queues()`: central ethtool-triggered reconfiguration path that drains requests, disables queues/interrupts/NAPI, rebuilds IQ/OQ state, recreates gather lists/workqueues, and optionally informs firmware of new queue counts.
  - `lio_get_ethtool_stats()` / `lio_vf_get_ethtool_stats()`: flatten firmware stats, queue stats, and host stats into ethtool’s string-indexed arrays.
  - `octnet_get_intrmod_cfg()` / `octnet_set_intrmod_cfg()` and `lio_get_intr_coalesce()` / `lio_set_intr_coalesce()`: adaptive and fixed interrupt moderation control through soft commands and direct CSR programming.
  - `lio_get_regs()` with `cn23xx_read_csr_reg()`, `cn23xx_vf_read_csr_reg()`, `cn6xxx_read_csr_reg()`, `cn6xxx_read_config_reg()`: debugging register dumps keyed by chip family.
  - `lio_get_fecparam()` / `lio_set_fecparam()`: ethtool FEC wrapper over core-layer `liquidio_get_fec()` / `liquidio_set_fec()`.
- Dependencies/configuration:
  - Depends on the core-layer control helpers from `lio_core.c` (`liquidio_set_feature`, `liquidio_get_speed`, `liquidio_get_fec`, `liquidio_setup_io_queues`, `lio_setup_glists`, `setup_rx_oom_poll_fn`, `cleanup_rx_oom_poll_fn`, `lio_wait_for_clean_oq`).
  - Uses chip-specific register definitions from `cn66xx_regs.h`, `cn23xx_pf_device.h`, and `cn23xx_vf_device.h`.
  - Stats string tables (`oct_stats_strings`, `oct_vf_stats_strings`, `oct_iq_stats_strings`, `oct_droq_stats_strings`) define the ABI/order of ethtool stats output.
- Integration role:
  - This is the operational management layer above the datapath: userspace ethtool requests land here, then become soft commands, CSR writes, or full queue resets.
  - `liquidio_set_ethtool_ops()` installs PF vs VF operation tables, so this file is the public management API surface for each netdev.
- Risks and study notes:
  - Firmware version gating uses plain `strcmp()` against strings like `"1.6.1"` and `"1.7.1"`, which is lexicographic rather than semantic version comparison.
  - `lio_ethtool_set_channels()` and `lio_ethtool_set_ringparam()` set `LIO_IFSTATE_RESETTING` and may stop the netdev before calling `lio_reset_queues()`, but on some error exits they do not visibly clear the resetting bit or reopen the interface.
  - `cn23xx_read_csr_reg()` has suspicious nested/reused `for (i ...)` loops in the register-dump code; output ordering and coverage look fragile.
  - `lio_reset_queues()` mixes queue-count changes and descriptor-count changes in one long teardown/rebuild path; understanding error handling requires reading it alongside `liquidio_setup_io_queues()` and interrupt reallocation in `lio_core.c`.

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
