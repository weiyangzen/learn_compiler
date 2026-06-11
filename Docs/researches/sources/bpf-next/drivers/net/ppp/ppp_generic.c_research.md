# Research: sources/bpf-next/drivers/net/ppp/ppp_generic.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/ppp_generic.c`
Purpose: the core PPP subsystem. It owns `/dev/ppp`, PPP netdevices/units, channel attachment, protocol filtering/modes, compression lifecycle, optional multilink, and TX/RX data paths between network stack, userland, and channel drivers.

Important symbols/configuration:
- `struct ppp_file` abstracts `/dev/ppp` endpoints for both interfaces and channels.
- `struct ppp` is the per-interface/multilink bundle state: channels list, compression state, VJ compression, NP modes, filters, timestamps, per-netdevice linkage.
- `struct channel` is the per-channel kernel object attached to `struct ppp_channel`, with optional bridge target and per-channel queues.
- `ppp_device_fops` implements `/dev/ppp`; unattached ioctls create/attach units or channels.
- `ppp_net_ops` and `ppp_link_ops` provide per-netns state and rtnetlink creation for PPP devices.
- Compression registry is `compressor_list`; generic PPP dynamically binds compressors via `ppp_set_compress()`.

Dependencies:
- Netdevice core, per-net namespace APIs, `idr`, `rtnetlink`, skbs.
- PPP channel ABI (`include/linux/ppp_channel.h`) and compressor ABI (`ppp-comp.h`).
- Optional `slhc_vj`, BPF filters, multilink logic under config guards.

Integration role:
- Channel drivers call `ppp_register_channel()` and later feed frames through `ppp_input()` / `ppp_input_error()`.
- Net stack sends packets via `ppp_start_xmit()`; generic PPP prepends PPP protocol, applies VJ/CCP compression, and dispatches to channels.
- Userland `pppd` controls interfaces/channels through `/dev/ppp` ioctls and read/write queues.

Risks:
- Very high concurrency complexity: `ppp_mutex`, per-net locks, per-unit RX/TX locks, channel upl/down locks, RCU, waitqueues, and per-CPU recursion guards.
- Lifetime management spans file refs, netdevice refs, channel refs, and bridge refs.
- Compression state transitions depend on CCP packet sniffing (`ppp_ccp_peek()`), so malformed or reordered control traffic can have data-path effects.
- Bridging and multilink add distinct alternate forwarding paths that bypass normal unit processing.

Study notes:
- Best reading order: device/file model (`ppp_file`, open/read/write/ioctl), then channel registration/attach, then TX path (`ppp_start_xmit` -> `ppp_prepare_tx_skb` -> `ppp_push`), then RX path (`ppp_input` -> `ppp_receive_*`).
- `ppp_prepare_tx_skb()` is the main “policy” function for outbound filters, timestamps, VJ compression, CCP compression, and loop-traffic mode.
- `ppp_decompress_frame()` deliberately leaves protocol decompression to algorithm-specific code for `PPP_COMP` frames.
- `CONFIG_PPP_MULTILINK` code materially changes sequencing, fragmentation, and receive reconstruction behavior.
