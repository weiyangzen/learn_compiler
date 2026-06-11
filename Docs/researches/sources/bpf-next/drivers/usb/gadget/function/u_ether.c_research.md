# Research: sources/bpf-next/drivers/usb/gadget/function/u_ether.c

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_ether.c`
- Purpose: reusable Ethernet-over-USB link layer for gadget functions such as ECM/EEM/RNDIS/NCM subset drivers.
- Key symbols: `struct eth_dev` owns the `net_device`, gadget link pointer, tx/rx USB request pools, work item, framing hooks (`wrap`/`unwrap`), MAC addresses, and queue tuning. Core paths are `rx_submit()/rx_complete()`, `eth_start_xmit()`, `gether_connect()/gether_disconnect()`, and `gether_setup_name()`.
- Configuration: `GETHER_MAX_MTU_SIZE` limits MTU to avoid 32K allocations; `DEFAULT_QLEN` is scaled by `qlen()` for high/super-speed gadgets; `zlp`, fixed-length framing, and multi-frame behavior come from `struct gether`.
- Dependencies: Linux netdev/ethtool/skbuff APIs, USB gadget endpoints, CDC packet filter constants, workqueues, and the public `u_ether.h` contract.
- Integration role: higher-level USB functions provide endpoints plus optional framing/open/close callbacks; this layer registers the network interface, manages request pools, and handles suspend/resume and carrier state.
- Risks: heavy reliance on spinlock ordering around `dev->lock` and `req_lock`; a mistake in caller framing hooks can corrupt RX/TX pipeline. `get_ether_addr()` does not visibly validate `hex_to_bin()` intermediate values before combining bytes. Disconnect/stop logic depends on endpoint disable side effects to flush I/O.
- Study notes: RX path queues raw USB payloads into `rx_frames`, optionally unwraps protocol-specific framing, then injects packets with `netif_rx()`. TX path filters multicast/broadcast using CDC packet filter bits before USB queueing. The exported helpers split netdev registration from gadget attachment so configfs users can defer parent-child device wiring.
