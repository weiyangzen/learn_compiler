## `sources/bpf-next/net/9p/trans_fd.c`
Purpose: generic 9P fd-backed transport, also reused by deprecated socket-based TCP/UNIX transports. It multiplexes outstanding 9P requests over blocking kernel file/socket objects using poll + workqueues.

Important symbols/configuration:
- `struct p9_conn` is the core mux state: sent/unsent request lists, current read/write request, poll wait slots, work items, and `wsched` bitfield (`Rworksched`, `Rpending`, `Wworksched`, `Wpending`).
- `struct p9_trans_fd` binds read/write `struct file *` handles to one `p9_conn`.
- `p9_fd_request`, `p9_fd_cancel`, `p9_fd_cancelled` implement the `p9_trans_module` request lifecycle.
- `p9_conn_cancel` is the error fanout path: sets `m->err`, marks all queued requests `REQ_STATUS_ERROR`, and invokes `p9_client_cb`.
- Transport modules exposed here: `p9_tcp_trans`, `p9_unix_trans`, `p9_fd_trans`.
- `MAXPOLLWADDR` limits how many wait queues can be registered per connection poll cycle.

Dependencies/integration:
- Depends on 9P core helpers from `net/9p/client.h` and `transport.h` such as `p9_tag_lookup`, `p9_parse_header`, `p9_client_cb`, `p9_req_get/put`, `v9fs_register_trans`.
- TCP/UNIX creation paths use kernel socket APIs, then convert sockets into `struct file *` via `sock_alloc_file`.
- Registered at module init as selectable 9P transports.

Risks:
- Concurrency is delicate: request list transitions, status updates, and work scheduling rely on spinlocks plus atomic bitops; misordering would corrupt request state.
- `p9_fd_read` snapshots `f_pos` into a local `pos`, but `p9_fd_write` writes through `ts->wr->f_pos` directly; mixed shared file state could matter for unusual non-socket fds.
- `p9_pollwait` has only two wait slots; additional poll wait addresses are dropped with a debug error.
- `p9_fd_open` intentionally races on `f_flags |= O_NONBLOCK`; comment documents this as tolerated, but behavior depends on userspace/concurrent mounts not undoing flags.
- `p9_fd_close` does unconditional `fput` on both `rd` and `wr`; if they alias, double `fput` is intentional only because `fget` was performed separately for `fd` transport, while socket path adds a separate `get_file`.

Study notes:
- Read `p9_read_work` and `p9_write_work` as the main protocol engine.
- The file is a good reference for how the Linux 9P core expects transports to drive `REQ_STATUS_*` transitions and callbacks.

## `sources/bpf-next/net/9p/trans_rdma.c`
Purpose: RDMA-based 9P transport derived conceptually from `trans_fd.c`, replacing poll/workqueue IO with RDMA CM, QP, CQ, and posted send/receive work requests.

Important symbols/configuration:
- `struct p9_trans_rdma` owns CM/QP/CQ resources, semaphores for SQ/RQ depth, state machine, and `excess_rc` accounting.
- RDMA state enum: `P9_RDMA_INIT` through `P9_RDMA_CLOSED`.
- `struct p9_rdma_context` is per-WR completion state; for sends it holds `req`, for receives it holds `rc`.
- `rdma_request` posts a receive buffer first, then posts send, and handles the “posted recv without matching request” case via `excess_rc`.
- `recv_done` parses reply headers, resolves tag with `p9_tag_lookup`, and hands response buffers to the matching request.
- Module config comes from `struct p9_rdma_opts` in `fs_context`; `show_options` exposes `port`, `sq`, `rq`, `timeout`, `privport`.

Dependencies/integration:
- Built on RDMA CM and IB verbs (`rdma_cm.h`, `ib_verbs.h`).
- Uses 9P core request/callback routines and mount option parsing already stored in `v9fs_context`.
- Registers one transport module, `p9_rdma_trans`, with `pooled_rbuffers = true` and `supports_vmalloc = false`.

Risks:
- `p9_cm_event_handler` uses `BUG_ON` for state sequencing; unexpected CM events can crash the kernel rather than degrade gracefully.
- Error path in `rdma_create_trans` always returns `-ENOTCONN`, losing more specific failure causes.
- `recv_done` treats duplicate replies as a hard transport failure by forcing `P9_RDMA_FLUSHING` and `Disconnected`.
- `rdma_close` disconnects and immediately destroys transport resources; correctness depends on RDMA core teardown ordering.
- `rq_sem`/`sq_sem` bound queue depth, but posted receive leakage is manually tracked via `excess_rc`; this is subtle and worth tracing carefully.

Study notes:
- Compare `rdma_request` with `p9_fd_request`: same 9P request lifecycle, very different IO model.
- `excess_rc` is the main transport-specific subtlety; it compensates for the inability to retract a posted receive.

## `sources/bpf-next/net/9p/trans_usbg.c`
Purpose: combined USB gadget function driver plus 9P transport, allowing a USB peripheral to mount a host-exported filesystem over a simple bulk IN/OUT gadget protocol.

Important symbols/configuration:
- `struct f_usb9pfs` is both USB function runtime and 9P transport state: endpoints, `usb_request`s, `p9_client`, completions, buffer length.
- `struct f_usb9pfs_opts` / `struct f_usb9pfs_dev` manage configfs-instantiated gadget instances and tag-based lookup.
- Transport methods: `p9_usbg_create`, `p9_usbg_close`, `p9_usbg_request`, `p9_usbg_cancel`.
- USB request flow: `usb9pfs_transmit` queues IN transfer; `usb9pfs_tx_complete` marks request sent; `usb9pfs_queue_rx` queues OUT request; `usb9pfs_rx_complete` parses header and delivers reply.
- Configfs attribute `buflen` controls transfer buffer sizing; default is `16384`.
- `DECLARE_USB_FUNCTION(usb9pfs, ...)` exports gadget-function instantiation.

Dependencies/integration:
- Depends on composite gadget infrastructure and configfs-backed USB function instances.
- Integrates with 9P by registering `p9_usbg_trans`; mount source string is matched against per-instance `tag`.
- Shares request tag resolution logic with other 9P transports via `p9_parse_header`, `p9_tag_lookup`, `p9_client_cb`.

Risks:
- Transport is essentially single-flight: `p9_usbg_request` serializes on `received` then `send`, so throughput/concurrency is intentionally narrow.
- `p9_usbg_request` never sets `REQ_STATUS_UNSENT`, but `p9_usbg_cancel` only handles that state; cancel path looks ineffective for in-flight requests.
- `usb9pfs_clear_tx` only inspects `in_req->context`; receive-side cleanup/error propagation appears thinner.
- `p9_usbg_create` matches device tags with `strncmp(devname, dev->tag, strlen(devname))`, so prefix matches can succeed unexpectedly.
- `client->trans_mod->maxsize = usb9pfs->buflen` mutates the transport module field at runtime, which is unusual shared state.

Study notes:
- This file is half transport, half gadget-function implementation; study the configfs instance lifecycle separately from the request path.
- Descriptor blocks show the ABI surface to the USB host: vendor-specific interface with exactly two bulk endpoints.

## `sources/bpf-next/net/9p/trans_virtio.c`
Purpose: default 9P transport for virtio environments, using a single virtqueue and optional zero-copy page-pinned data paths.

Important symbols/configuration:
- `struct virtio_chan` holds channel ownership (`inuse`), virtqueue state, wait queue, SG array, mount `tag`, and per-channel pinned-page limit.
- `req_done` drains completed virtqueue buffers and completes requests via `p9_client_cb`.
- `p9_virtio_request` issues normal copied requests using scatterlists built from `req->tc` and `req->rc`.
- `p9_virtio_zc_request` supports zero-copy payloads by mapping pages from `iov_iter` into SG entries; static header remains in `req->rc.sdata`.
- `p9_get_mapped_pages`, `pack_sg_list`, `pack_sg_list_p`, and `handle_rerror` are the core data-shaping helpers.
- Device/transport discovery is by virtio mount tag (`VIRTIO_9P_MOUNT_TAG`) exposed via sysfs attribute `mount_tag`.
- Transport module is marked `.def = true`.

Dependencies/integration:
- Depends on virtio core plus `virtio_9p.h`.
- Uses `trans_common.h` and 9P client APIs.
- Registers both a `virtio_driver` and a `p9_trans_module`; runtime matching happens by mount source name against `chan->tag`.

Risks:
- `WRITE_ONCE(req->status, REQ_STATUS_SENT)` happens before queue submission completes; this is deliberate but means error cleanup must drop refs carefully.
- Zero-copy path heavily depends on correct pinned-page accounting through global `vp_pinned`; leaks or mismatched decrements would stall future requests.
- `handle_rerror` only reconstructs error payloads into static buffers and explicitly truncates long replies.
- `p9_virtio_remove` busy-waits for `chan->inuse` to clear and emits emergency logs after 10 seconds; teardown under wedged users can hang long.
- Scatterlist packing assumes request size/page calculations stay under `VIRTQUEUE_NUM`; BUG_ONs enforce invariants.

Study notes:
- This is the most feature-rich 9P transport here and the main reference for zero-copy integration with the 9P request model.
- Compare normal vs ZC request paths to understand how protocol headers stay copied while bulk data bypasses staging buffers.

## `sources/bpf-next/net/9p/trans_xen.c`
Purpose: Xen frontend transport for 9P using shared-memory rings, grant references, and event channels.

Important symbols/configuration:
- `struct xen_9pfs_front_priv` is per-share state: xenbus device, export `tag`, client pointer, and array of data rings.
- `struct xen_9pfs_dataring` is per-ring shared-memory transport state: interface page, grant refs, event channel/IRQ, work item, and wait queue.
- `XEN_9PFS_NUM_RINGS` is fixed at 2; ring selection is `tag % XEN_9PFS_NUM_RINGS`.
- `p9_xen_request` waits for ring space, copies request bytes into the outbound ring, marks `REQ_STATUS_SENT`, notifies backend, and drops the request ref.
- `p9_xen_response` drains inbound ring data in workqueue context, parses a small packed header, copies full replies into `req->rc.sdata`, then calls `p9_client_cb`.
- Xenbus init path negotiates backend version/ring sizing and publishes grant refs + event channels.

Dependencies/integration:
- Depends on Xen frontend infrastructure (`xenbus`, grant tables, event channels) and Xen 9pfs interface definitions.
- Registered as a 9P transport module and as a Xen frontend driver.
- Transport selection is by xenstore `tag` matched against mount source.

Risks:
- `p9_xen_create` simply assigns `priv->client = client`; there is no visible exclusivity or `inuse` guard, so concurrent mounts against the same tag could overwrite the client pointer.
- `p9_xen_request` calls `p9_req_put` immediately after enqueuing; reply delivery relies on core-side ref ownership assumptions.
- `p9_xen_response` calls `p9_tag_lookup(priv->client, h.tag)` without explicit client null check after frontend close/removal.
- Shared-ring math and memory barriers are central; mistakes would corrupt protocol framing.
- `p9_xen_trans.maxsize` is mutated during frontend init based on negotiated ring size, so effective transport size depends on backend capabilities.

Study notes:
- The transport is structurally simple: copy into shared ring, interrupt backend, later copy out of inbound ring.
- Xenbus negotiation code is part of the transport contract; study `xen_9pfs_front_init` with the ring allocator together.

## `sources/bpf-next/net/Kconfig`
Purpose: top-level networking subsystem Kconfig menu. It gates core networking support and recursively includes protocol/subsystem Kconfig trees.

Important symbols/configuration:
- `menuconfig NET` is the global root and selects foundational helpers like `NLATTR`, `GENERIC_NET_UTILS`, `BPF`.
- Subtree includes relevant here: `source "net/9p/Kconfig"`, `source "net/appletalk/Kconfig"`, `source "net/atm/Kconfig"`.
- `CONFIG_INET`, `CONFIG_NETFILTER`, `CONFIG_WIRELESS`, `CONFIG_NET_9P`, `CONFIG_ATALK`, `CONFIG_ATM` are major feature toggles exposed from here or included subtrees.
- Misc generic toggles affecting networking internals include `PCPU_DEV_REFCNT`, `MAX_SKB_FRAGS`, `RPS`, `XPS`, `PAGE_POOL`, `ETHTOOL_NETLINK`.

Dependencies/integration:
- This file is the entry point wiring all net/ subdirectories into kernel configuration.
- Included subsystem Kconfigs determine whether corresponding `net/*/Makefile` objects are built.

Risks:
- Large umbrella file; the main risk is misreading included subtree dependencies as local definitions.
- Several defaults are `y`; enabling `NET` pulls in substantial supporting infrastructure automatically.

Study notes:
- For subset A, the important observation is that AppleTalk and ATM are optional subtrees under `NET`, while 9P is also sourced from here but its detailed Kconfig is not shown.

## `sources/bpf-next/net/Kconfig.debug`
Purpose: optional debugging knobs for networking internals.

Important symbols/configuration:
- `NET_DEV_REFCNT_TRACKER` and `NET_NS_REFCNT_TRACKER` enable `REF_TRACKER`-based debugging for device/netns references.
- `DEBUG_NET` enables generic extra networking sanity checks.
- `DEBUG_NET_SMALL_RTNL` adds extra per-netns mutex coverage during RTNL conversion and selects `PROVE_LOCKING`.

Dependencies/integration:
- Depends on `DEBUG_KERNEL`, `NET`, and in some cases `STACKTRACE_SUPPORT` / `LOCK_DEBUGGING_SUPPORT`.
- Pure configuration; no direct runtime logic shown here.

Risks:
- Mainly performance and memory overhead, plus increased lock sensitivity when enabled.

Study notes:
- Relevant when studying lock-heavy code in AppleTalk and 9P transports; these options can expose latent concurrency issues.

## `sources/bpf-next/net/Makefile`
Purpose: top-level build wiring for the networking tree.

Important symbols/configuration:
- Conditionally includes `9p/` via `obj-$(CONFIG_NET_9P) += 9p/`.
- Includes `appletalk/` via `obj-$(CONFIG_ATALK) += appletalk/`.
- Includes `atm/` via `obj-$(CONFIG_ATM) += atm/`.
- Core networking always builds `devres.o socket.o core/` plus several unconditional directories.

Dependencies/integration:
- Connects Kconfig symbols to subdirectory builds.
- For this subset, it is the direct build entry point for the shown 9P, AppleTalk, and ATM subtrees.

Risks:
- None in logic; this is straightforward object list wiring.

Study notes:
- Use alongside subsystem `Makefile`s to see which source files are always present vs gated by `PROC_FS`, `SYSCTL`, or feature suboptions.

## `sources/bpf-next/net/appletalk/Kconfig`
Purpose: configuration entry for AppleTalk protocol support.

Important symbols/configuration:
- `config ATALK` is a tristate.
- Selects `LLC`, reflecting AppleTalk’s dependence on LLC/SNAP framing in this implementation.

Dependencies/integration:
- Included from `net/Kconfig`; enables `net/appletalk/Makefile`.
- User-space note points to `netatalk`, but no code dependency is implied here.

Risks:
- None in code; key detail is that enabling AppleTalk also enables LLC.

Study notes:
- Minimal Kconfig; real behavior lives in `ddp.c`, `aarp.c`, proc/sysctl files.

## `sources/bpf-next/net/appletalk/Makefile`
Purpose: build wiring for AppleTalk sources.

Important symbols/configuration:
- `appletalk-y := aarp.o ddp.o` are the core objects.
- `atalk_proc.o` is added only with `CONFIG_PROC_FS`.
- `sysctl_net_atalk.o` is added only with `CONFIG_SYSCTL`.

Dependencies/integration:
- Bound to `CONFIG_ATALK`.
- Shows that proc/sysctl support is modular within the AppleTalk subtree.

Risks:
- None; useful for understanding which observability/config files are optional.

Study notes:
- Core protocol stack exists without proc/sysctl helpers.

## `sources/bpf-next/net/appletalk/aarp.c`
Purpose: AppleTalk Address Resolution Protocol implementation for Ethernet ELAP, plus proxy AARP support and proc-visible table iteration support.

Important symbols/configuration:
- Global tunables: `sysctl_aarp_expiry_time`, `sysctl_aarp_tick_time`, `sysctl_aarp_retransmit_limit`, `sysctl_aarp_resolve_time`.
- `struct aarp_entry` models resolved, unresolved, and proxy entries, with skb queueing for unresolved packets.
- Three hash tables: `resolved`, `unresolved`, `proxies`.
- Timer-driven maintenance via `aarp_timer`, `__aarp_kick`, `__aarp_expire_timer`, `aarp_expire_timeout`.
- Core protocol routines: `aarp_send_probe`, `__aarp_send_query`, `aarp_send_reply`, `aarp_rcv`, `aarp_send_ddp`.
- Exported helpers used by DDP: `aarp_send_ddp`, `aarp_proxy_remove`.

Dependencies/integration:
- Depends on AppleTalk structures/functions from `linux/atalk.h`, device address lookup via `atalk_find_dev_addr`, and SNAP registration via `register_snap_client`.
- Works with DDP transmit/receive paths and device notifier handling.
- Optional proc iteration API (`aarp_seq_ops`) is consumed by `atalk_proc.c`.

Risks:
- Single global `aarp_lock` protects all tables; simple but coarse.
- `unresolved_count` is incremented on new unresolved entries and decremented on resolution, but expiration helpers shown here do not visibly decrement it; worth checking broader semantics because timer scheduling depends on it.
- Address probing and proxy probing sleep (`msleep`) outside the lock, then re-enter; correctness depends on status flags surviving races.
- Comments note missing generic neighbour-discovery reuse and incomplete support for other media.

Study notes:
- Study `aarp_send_ddp` together with `ddp.c` send path; unresolved entries queue outgoing DDP frames until resolution.
- This file combines protocol logic, caching, retry policy, and operator observability.

## `sources/bpf-next/net/appletalk/atalk_proc.c`
Purpose: `/proc/net/atalk/*` reporting for AppleTalk interfaces, routes, sockets, and AARP entries.

Important symbols/configuration:
- Seq iterators and show functions for:
  - `atalk/interface`
  - `atalk/route`
  - `atalk/socket`
  - `atalk/arp` via `aarp_seq_ops`
- Uses global AppleTalk lists/locks: `atalk_interfaces`, `atalk_routes`, `atalk_sockets`.

Dependencies/integration:
- Built only with `CONFIG_PROC_FS`.
- Initialized from `atalk_proc_init` called by `ddp.c` module init.
- Consumes `aarp_seq_ops` defined in `aarp.c`.

Risks:
- `atalk_seq_route_show` prints `atrtr_default` whenever set, regardless of iterator position, so output mixes default route with iterated route rows.
- Proc reporting relies on global init net only.

Study notes:
- Useful for mapping internal global lists to user-visible state while reading `ddp.c` and `aarp.c`.

## `sources/bpf-next/net/appletalk/ddp.c`
Purpose: main AppleTalk DDP protocol stack implementation: sockets, interface/routing tables, packet receive/transmit, ioctl management, module init/teardown.

Important symbols/configuration:
- Global protocol state:
  - socket hash/list: `atalk_sockets`, `atalk_sockets_lock`
  - routing list: `atalk_routes`, `atalk_routes_lock`
  - interface list: `atalk_interfaces`, `atalk_interfaces_lock`
  - default route: `atrtr_default`
- Socket lifecycle: `atalk_create`, `atalk_bind`, `atalk_connect`, `atalk_sendmsg`, `atalk_recvmsg`, `atalk_release`.
- Routing/interface management: `atrtr_create/delete/find`, `atif_add_device/drop_device/probe_device`, `atif_ioctl`, `atrtr_ioctl`.
- RX paths: `atalk_rcv` for DDP/SNAP and `ltalk_rcv` for LocalTalk short-header expansion.
- TX path: `atalk_sendmsg` builds DDP header, resolves route, computes checksum, and sends via `aarp_send_ddp` / direct loopback.
- Registered protocol family: `PF_APPLETALK`; socket ops in `atalk_dgram_ops`.

Dependencies/integration:
- Depends on `aarp.c` for address resolution/probing and on proc/sysctl optional helpers.
- Registers SNAP client for DDP and packet handlers for LocalTalk / PPPTalk.
- Uses generic socket, notifier, routing, and skb helpers from the networking core.

Risks:
- Many global mutable lists protected by rwlocks; lock-order comment notes `atalk_routes_lock --> iface_lock`.
- Routing and device teardown must coordinate with sockets and queued skbs; bugs would likely be use-after-free or stale route/interface references.
- Probe/address assignment logic modifies interface status flags in place and relies on AARP asynchronous responses.
- Several legacy behaviors are intentionally permissive, e.g. broadcast connect warning instead of hard failure.
- Namespace support is effectively absent beyond rejecting non-`init_net`.

Study notes:
- This is the core AppleTalk file; read in layers:
  1. socket table and lifetime
  2. interface/route tables
  3. RX/TX packet paths
  4. ioctl/control plane
- `atalk_rcv` + `atalk_route_packet` show how local delivery vs forwarding is decided.

## `sources/bpf-next/net/appletalk/sysctl_net_atalk.c`
Purpose: sysctl exposure for AppleTalk AARP timing/retry knobs.

Important symbols/configuration:
- `atalk_table` exports:
  - `aarp-expiry-time`
  - `aarp-tick-time`
  - `aarp-retransmit-limit`
  - `aarp-resolve-time`
- Uses `proc_dointvec_jiffies` for jiffy-based timers and `proc_dointvec` for retry count.

Dependencies/integration:
- Built only with `CONFIG_SYSCTL`.
- Registers under `net/appletalk` in `init_net`.
- Directly manipulates globals defined in `aarp.c`.

Risks:
- No validation beyond generic sysctl handlers; extreme values could distort retry/expiry behavior.

Study notes:
- Small file, but it explains where AARP tuning variables are surfaced administratively.

## `sources/bpf-next/net/atm/Kconfig`
Purpose: configuration entry for ATM networking and bridged RFC2684 support.

Important symbols/configuration:
- `config ATM` enables the ATM subsystem.
- `config ATM_BR2684` enables Ethernet-over-ATM bridging/routed RFC1483/2684 support; depends on `ATM && INET`.
- `config ATM_BR2684_IPFILTER` enables per-VC IP filtering as an experimental option.

Dependencies/integration:
- Included from `net/Kconfig`.
- Drives `net/atm/Makefile` object selection.

Risks:
- `ATM_BR2684_IPFILTER` is explicitly labeled experimental.

Study notes:
- Relevant for understanding why `br2684.c` has optional IP filter code and why it depends on IP support.

## `sources/bpf-next/net/atm/Makefile`
Purpose: build wiring for the ATM subtree.

Important symbols/configuration:
- Core ATM aggregate object `atm.o` is composed from `addr.o pvc.o signaling.o svc.o ioctl.o common.o atm_misc.o raw.o resources.o atm_sysfs.o`, plus `proc.o` under `CONFIG_PROC_FS`.
- `br2684.o` is built under `CONFIG_ATM_BR2684`.
- `pppoatm.o` under `CONFIG_PPPOATM`.

Dependencies/integration:
- Ties `CONFIG_ATM` and related options to compiled objects.

Risks:
- None; key value is seeing `atm_sysfs.o` as part of core ATM and `br2684.o` as optional.

Study notes:
- `atm.o` is a linked aggregate; these individual sources are not standalone modules.

## `sources/bpf-next/net/atm/addr.c`
Purpose: local ATM address registry for per-device SVC/LECS addresses.

Important symbols/configuration:
- Validation helpers: `check_addr`, `identical`.
- Core operations:
  - `atm_reset_addr`
  - `atm_add_addr`
  - `atm_del_addr`
  - `atm_get_addr`
- `notify_sigd` signals the ATM signaling daemon about interface-address changes via `sigd_enq`.

Dependencies/integration:
- Operates on `struct atm_dev` lists `local` and `lecs`, protected by `dev->lock`.
- Uses signaling-layer interface from `signaling.h`.

Risks:
- `atm_get_addr` allocates under spinlock with `GFP_ATOMIC`; safe but costly for large address lists.
- `check_addr` enforces null-terminated public address strings and valid family, so malformed userspace data is rejected early.

Study notes:
- Local vs LECS addresses are handled through the same list logic with a head selector.

## `sources/bpf-next/net/atm/addr.h`
Purpose: header exposing the ATM address registry API.

Important symbols/configuration:
- Declares `atm_reset_addr`, `atm_add_addr`, `atm_del_addr`, `atm_get_addr`.

Dependencies/integration:
- Included by ATM core components needing local-address management.

Risks:
- None; thin API surface.

Study notes:
- Useful only as the public contract for `addr.c`.

## `sources/bpf-next/net/atm/atm_misc.c`
Purpose: shared ATM utility functions for memory accounting, PCR goal selection, and SONET statistics copying/subtraction.

Important symbols/configuration:
- `atm_charge` / `atm_alloc_charge` manage receive memory accounting against `sk_rmem_alloc` and `sk_rcvbuf`.
- `atm_pcr_goal` encodes policy for choosing effective PCR from traffic parameters.
- `sonet_copy_stats` / `sonet_subtract_stats` translate atomic kernel stats to/from exported structures.

Dependencies/integration:
- Used by ATM drivers and core; all shown helpers are exported symbols.

Risks:
- `atm_alloc_charge` precharges based on `SKB_TRUESIZE(pdu_size)` then adjusts after allocation; callers rely on this accounting discipline.
- `atm_pcr_goal` returns signed values with overloaded semantics (positive = round up from min, negative = round down from pcr/max, zero = use maximum), so misuse is easy if callers ignore contract comments.

Study notes:
- Read the `atm_pcr_goal` comment closely; it is the main behavioral content in this file.

## `sources/bpf-next/net/atm/atm_sysfs.c`
Purpose: sysfs/class integration for ATM devices.

Important symbols/configuration:
- Exposes device attributes:
  - `type`
  - `address` (ESI/MAC-like bytes)
  - `atmaddress` (formatted ATM local addresses)
  - `atmindex`
  - `carrier`
  - `link_rate`
- Defines ATM device class `atm_class` and uevent naming `NAME=%s%d`.
- Lifecycle helpers:
  - `atm_register_sysfs`
  - `atm_unregister_sysfs`
  - `atm_sysfs_init`
  - `atm_sysfs_exit`

Dependencies/integration:
- Operates on `struct atm_dev` and its `class_dev`.
- Uses address lists maintained by `addr.c`.

Risks:
- `atm_unregister_sysfs` only calls `device_del`; final free is deferred to device release callback, so callers must respect lifetime rules.
- `atmaddress_show` formats multiple addresses into a single buffer without pagination; bounded by `PAGE_SIZE`.

Study notes:
- Good reference for the kernel’s sysfs exposure of ATM-specific identity and link state.

## `sources/bpf-next/net/atm/br2684.c`
Purpose: RFC1483/2684 Ethernet-over-ATM netdevice backend, supporting bridged or routed payloads over ATM AAL5 VCCs.

Important symbols/configuration:
- `struct br2684_dev` represents one exposed netdevice, with payload mode (`p_bridged` or `p_routed`) and attached VCC list.
- `struct br2684_vcc` wraps an `atm_vcc`, encapsulation mode (`e_vc` or `e_llc`), old callback hooks, queue-space tracking, and optional IP filter.
- TX path: `br2684_start_xmit` -> `br2684_xmit_vcc`, prepending LLC/SNAP or VC padding as required.
- RX path: `br2684_push`, decoding encapsulation and feeding skb into the net stack.
- Control plane:
  - `br2684_create` creates a netdevice from userspace ioctl.
  - `br2684_regvcc` attaches a connected ATM VCC as backend.
  - `br2684_ioctl` handles `ATM_SETBACKEND` / `ATM_NEWBACKENDIF` and optional filter setup.
- Queue control uses `atomic_t qspace` plus chained `pop` callback to wake the netdev queue.

Dependencies/integration:
- Depends on ATM core VCC callbacks, ATM ioctls, and Linux netdevice APIs.
- Optional proc output shows devices/VCCs under `/proc`.
- Optional `CONFIG_ATM_BR2684_IPFILTER` adds per-VCC destination-prefix filtering for IPv4/ARP.

Risks:
- Callback chaining is fragile: `br2684_regvcc` replaces `push`, `pop`, `release_cb`, and `owner`; teardown must restore them correctly.
- Only one VCC per device is effectively supported in current logic despite list-based structures.
- `br2684_close_vcc` calls `old_push(..., NULL)` as destruction signal; that convention must be honored by the previous backend.
- Encapsulation parsing in RX is strict; malformed frames count as RX errors and are dropped.
- Queue backpressure is approximate (`qspace` initialized to 2) and tuned to avoid bufferbloat, not maximal throughput.

Study notes:
- The file is a good example of bridging a non-Ethernet transport into a Linux `net_device`.
- Read TX and RX paths together to understand encapsulation symmetry for `e_llc` vs `e_vc`, and bridged vs routed payload modes.
