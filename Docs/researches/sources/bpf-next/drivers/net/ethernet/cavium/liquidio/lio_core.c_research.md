# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_core.c

Source group: `group-002424-ff01da74e230`
Grouped report: `Docs/researches/groups/group-002424-ff01da74e230_research.md`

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
