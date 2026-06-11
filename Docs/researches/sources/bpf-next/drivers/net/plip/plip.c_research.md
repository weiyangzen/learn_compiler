# Research: sources/bpf-next/drivers/net/plip/plip.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/plip/plip.c`
Purpose: legacy PLIP network driver that exposes a parallel-port LapLink cable as a point-to-point Ethernet-like netdevice. It implements a nibble-based handshaking protocol over `parport`, packet framing/checksum, and netdevice lifecycle.

Important symbols/configuration:
- `struct net_local` is the per-device control block: work items, TX/RX state machines, parport ownership, IRQ/poll-mode state, locking.
- `enum plip_connection_state`, `enum plip_packet_state`, `enum plip_nibble_state` define the driver’s layered handshake/packet FSMs.
- Timing knobs are `PLIP_TRIGGER_WAIT`, `PLIP_NIBBLE_WAIT`, and module params `parport[]`, `timid`.
- `plip_netdev_ops` wires `ndo_open`, `ndo_stop`, `ndo_start_xmit`, and private ioctl handling.

Dependencies:
- Kernel net stack (`net_device`, skbs, header ops, `netif_rx`).
- Parallel port subsystem (`parport_register_dev_model`, `parport_claim/release`, port ops).
- Workqueues and spinlocks for deferred FSM progression.
- `linux/if_plip.h` for `SIOCDEVPLIP` timeout control ABI.

Integration role:
- `plip_attach()` is driven by `parport_driver.match_port`; it allocates/registers a netdevice per eligible parallel port.
- TX starts in `plip_tx_packet()`, then the workqueue-driven FSM in `plip_bh()` calls `plip_send_packet()` / `plip_receive_packet()`.
- Header rewriting via `plip_rewrite_address()` synthesizes Ethernet addresses from local IP state for DOS/Crynwr compatibility.

Risks:
- Complex IRQ disable/enable balancing and mixed IRQ/poll-mode logic; `plip_bh_timeout_error()` explicitly handles historical semantic changes.
- Heavy dependence on timing and stable status-line reads; fragile on slow/virtualized hardware.
- Multiple collision/timeout retry paths and deferred rescheduling make race analysis nontrivial.
- Uses fake Ethernet semantics over a non-Ethernet medium; address/protocol quirks are intentional compatibility hacks.

Study notes:
- Read around `plip_receive()`/`plip_send()` first; they are the core nibble protocol.
- Then follow the connection FSM dispatch table `connection_state_table[]`.
- Poll mode is only initialized when `dev->irq == -1`; the timer work item repeatedly calls `plip_interrupt()`.
