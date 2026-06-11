# Research: sources/bpf-next/drivers/net/usb/usbnet.c

Source group: `group-002713-53fb83ad5d4c`
Grouped report: `Docs/researches/groups/group-002713-53fb83ad5d4c_research.md`

## `sources/bpf-next/drivers/net/usb/usbnet.c`

- Purpose: generic USB network transport framework for many USB NIC-style drivers. It owns probe/open/stop/disconnect, RX/TX URB lifecycle, deferred error recovery, runtime PM, ethtool glue, suspend/resume, and helper control-message APIs.
- Important symbols/config:
  - Queue sizing and timing: `MAX_QUEUE_MEMORY`, `TX_TIMEOUT_JIFFIES`, `THROTTLE_JIFFIES`, `UNLINK_TIMEOUT_MS`, `usbnet_update_max_qlen()`.
  - Endpoint/status setup: `usbnet_get_endpoints()`, `init_status()`, `usbnet_status_start/stop()`.
  - RX path: `rx_submit()`, `rx_complete()`, `rx_process()`, `usbnet_skb_return()`, pause/resume helpers, `EVENT_RX_*` bits.
  - TX path: `usbnet_start_xmit()`, `tx_complete()`, `build_dma_sg()`, timeout handler.
  - Device lifecycle: `usbnet_probe()`, `usbnet_open()`, `usbnet_stop()`, `usbnet_disconnect()`, `usbnet_suspend()/resume()`.
  - Control channel helpers: sync/async `usbnet_{read,write}_cmd*()`.
  - Event/work machinery: `usbnet_defer_kevent()`, `usbnet_deferred_kevent()`, `usbnet_bh()`.
- Dependencies:
  - Strongly callback-driven through `struct driver_info`: `bind`, `unbind`, `reset`, `stop`, `check_connect`, `status`, `rx_fixup`, `tx_fixup`, `set_rx_mode`, `link_reset`, `recover`, `manage_power`.
  - Uses kernel USB, netdevice, ethtool, MII, workqueue, timer, PM-runtime, skb/URB APIs, and constants/flags from `linux/usb/usbnet.h`.
- Integration role:
  - This is the reusable substrate for minidrivers such as Zaurus/CDC variants. Subdrivers mostly supply policy/framing quirks while this file supplies transport, queuing, statistics, and power-management behavior.
  - Exports many GPL symbols, so ABI stability inside the kernel tree matters for other USB net drivers.
- Risks:
  - Heavy concurrency: RX/TX completion, workqueues, timers, suspend/resume, and unlink paths race on shared skb/URB state. `unlink_urbs()` explicitly grabs URB refs to avoid UAF during unlink/completion races.
  - Behavior is flag-sensitive; incorrect `driver_info->flags` can break interface selection, framing, PM, ZLP handling, or queue naming.
  - Error recovery throttling and `EVENT_RX_KILL` can temporarily suppress RX under persistent faults; useful to study when debugging “stalled” devices.
  - `usbnet_stop()` intentionally repeats `cancel_work_sync()`/`timer_delete_sync()` to break cyclic dependencies; this is unusual but documented inline.
- Study notes:
  - Read the core state machines around `skb_data.state` (`rx_start`, `rx_done`, `tx_done`, `unlink_start`, `rx_cleanup`) and the `done` queue first.
  - Follow how `usbnet_probe()` combines generic setup with subdriver callbacks and endpoint discovery.
  - For PM issues, trace `EVENT_DEV_ASLEEP`, deferred TX anchoring, and the distinction between `*_cmd()` and `*_cmd_nopm()` helpers.
