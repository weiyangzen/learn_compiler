# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_main.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_main.c`
- Purpose: core driver bootstrap/teardown and generic RX/TX-thread plumbing shared by SDIO/USB transports.
- Important symbols/config: global debug mask `rsi_zone_enabled`, logger `rsi_dbg()`, version printer `rsi_print_version()`, RX demux entry `rsi_read_pkt()`, constructor/destructor `rsi_91x_init()`/`rsi_91x_deinit()`, and the TX scheduler thread `rsi_tx_scheduler_thread()`.
- Integration role: allocates `struct rsi_hw` plus `struct rsi_common`, initializes queues/locks/timers/completions, chooses `coex_mode` from `oper_mode`, optionally attaches coexistence support, and exposes common packet parsing to transport-specific RX threads.
- Dependencies: transport code sets `adapter->host_intf_ops`; RX path calls `rsi_mgmt_pkt_recv()`, `rsi_indicate_pkt_to_os()`, and optional BT/coex handlers; TX scheduler calls `rsi_core_qos_processor()` when `init_done` is true.
- Risks: `rsi_read_pkt()` trusts firmware-provided frame descriptors for queue/length/offset parsing; malformed lengths can still push execution into the `fail` path after partial processing. Device teardown frees `adapter->rsi_dev` and `adapter` directly, so ownership must stay consistent across bus drivers.
- Study notes: this file is the best place to understand object lifetime and the transport-neutral receive framing model.
