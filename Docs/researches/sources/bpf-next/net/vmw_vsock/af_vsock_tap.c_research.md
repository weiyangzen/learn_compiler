# Research: sources/bpf-next/net/vmw_vsock/af_vsock_tap.c

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/af_vsock_tap.c`
- Purpose: Packet-tap support for AF_VSOCK monitoring devices, modeled after netlink tap delivery.
- Important symbols:
  - Global tap registry: `vsock_tap_all` guarded by `vsock_tap_lock` and traversed with RCU.
  - Public API: `vsock_add_tap()`, `vsock_remove_tap()`, `vsock_deliver_tap()`.
  - Only devices of type `ARPHRD_VSOCKMON` are accepted.
- Dependencies:
  - Consumes `struct vsock_tap` from `net/af_vsock.h`, SKB cloning, netdevice tx (`dev_queue_xmit()`), and RCU/network synchronization (`synchronize_net()`).
- Integration role:
  - Used by transports/common protocol code to mirror synthesized monitoring packets to all registered vsock monitor devices.
  - Decouples packet capture from transport internals through a `build_skb(void *opaque)` callback.
- Risks:
  - Delivery stops on first tap transmit error in `__vsock_deliver_tap()`, so one failing monitor can suppress delivery to later taps.
  - Module refcounting is manual (`__module_get`/`module_put`) and depends on correct add/remove symmetry.
- Study notes:
  - The tap layer does not interpret vsock protocol itself; transports build the monitor SKB shape.
  - RCU protects readers while add/remove still uses a spinlock for list mutation.
