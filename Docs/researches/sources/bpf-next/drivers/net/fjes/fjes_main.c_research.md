# Research: sources/bpf-next/drivers/net/fjes/fjes_main.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_main.c`
- Purpose: Main platform/netdev driver: ACPI discovery, platform device creation, netdevice lifecycle, IRQ dispatch, NAPI RX, TX path, MTU/VLAN handling, and asynchronous recovery/unshare tasks.
- Important symbols/config: module metadata, ACPI matching via `_STR == "Extended Socket"`, `fjes_probe/remove`, `fjes_open/close`, `fjes_xmit_frame`, `fjes_poll`, work handlers (`fjes_force_close_task`, `fjes_tx_stall_task`, `fjes_raise_intr_rxdata_task`, `fjes_watch_unshare_task`, `fjes_irq_watch_task`), and `fjes_netdev_ops`.
- Dependencies: Uses almost every helper from `fjes_hw.c`, plus NAPI, workqueues, ACPI namespace walking, and tracepoints.
- Integration role: This is the top-level Linux driver entry point. It discovers the device through ACPI motherboard resources, initializes the backend, and translates Linux TX/RX/link operations into the endpoint-sharing transport protocol.
- Risks:
  - TX path encodes destination endpoint from a locally administered MAC pattern `02:00:00:00:00:EPID`; anything outside that pattern is silently treated as locally consumed/dropped from the wire perspective.
  - Multicast TX accounting appears wrong: on successful multicast completion it increments `tx_bytes` by `1` instead of `len`.
  - Several recovery paths set `force_reset` and schedule `dev_close()`, so transient hardware issues can collapse the interface.
  - The interrupt watch task disables local IRQs and directly invokes `fjes_intr()`, which is unusual and worth careful review.
- Study notes: Start with `fjes_probe()`, then `fjes_open()`, then follow the steady-state data paths: `fjes_xmit_frame()` for transmit and `fjes_intr() -> fjes_rx_irq() -> fjes_poll()` for receive.
