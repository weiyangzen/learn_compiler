# Research: sources/bpf-next/include/linux/mii_timestamper.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mii_timestamper.h`
Purpose: abstraction for hardware packet timestamping devices reachable over MII/PHY-related buses.

Important symbols/configuration:
- `struct mii_timestamper` is the callback vtable for RX/TX timestamp requests, hwtstamp ioctl handling, link-state notifications, and ethtool timestamp capability reporting.
- `struct mii_timestamping_ctrl` is the controller-side interface that discovers/releases per-port timestamper instances.
- Registration APIs exist in two layers: controller registration and consumer registration by DT node/port.

Dependencies: device model, ethtool, skbuff, net_tstamp, and `struct phy_device`. Feature is gated by `CONFIG_NETWORK_PHY_TIMESTAMPING`.

Integration role: lets PHY drivers embed a `mii_timestamper`, while non-PHY timestamping hardware can supply one indirectly through a controller’s `probe_channel()` callback.

Risks:
- RX/TX callbacks hand ownership/timing obligations to the timestamper implementation; failure to complete via `netif_rx()` or `skb_complete_tx_timestamp()` will leak semantics to upper layers.
- Config-off stubs return `-EOPNOTSUPP` or `NULL`; users must not treat registration success as unconditional.

Study notes: the comments clearly separate PHY-embedded versus controller-provided timestamper models, which is the main architectural point of the header.
