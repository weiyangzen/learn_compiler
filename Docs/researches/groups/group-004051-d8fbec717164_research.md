## `sources/bpf-next/net/core/rtnetlink.c`
Purpose: core `NETLINK_ROUTE` dispatcher and serializer for link, bridge/FDB/MDB, and stats operations. It owns RTNL locking, message-handler registration, per-net rtnetlink socket setup, and the common encode/decode paths for `RTM_{NEW,GET,SET,DEL}LINK`, `RTM_*NEIGH`, `RTM_*MDB`, and `RTM_{GET,SET}STATS`.

Important symbols/configuration:
- RTNL lock API: `rtnl_lock()`, `__rtnl_unlock()`, `rtnl_unlock()`, plus per-net variants under `CONFIG_DEBUG_NET_SMALL_RTNL`.
- Handler registry: `struct rtnl_link`, `rtnl_msg_handlers[]`, `rtnl_register_internal()`, `rtnl_unregister_all()`, `__rtnl_register_many()`.
- Link-type registry: `rtnl_link_register()/unregister()`, `rtnl_link_ops_get()`, `rtnl_link_ops_put()`, `link_ops` list with SRCU lifetime control.
- AF-specific extension hooks: `rtnl_af_register()/unregister()`, `rtnl_af_lookup()`, `rtnl_af_ops` list.
- Major request paths: `rtnl_newlink()`, `rtnl_setlink()`, `rtnl_dellink()`, `rtnl_getlink()`, `rtnl_dump_ifinfo()`, `rtnl_stats_get()/dump()/set()`, `rtnl_fdb_*()`, `rtnl_mdb_*()`.
- Message building: `if_nlmsg_size()`, `rtnl_fill_ifinfo()`, `rtnl_fill_statsinfo()`, `rtmsg_ifinfo_build_skb()`.
- Policies: `ifla_policy`, `ifla_info_policy`, `ifla_vf_policy`, `ifla_port_policy`, `ifla_xdp_policy`, stats/MDB policies. These are ABI-critical for netlink validation.

Dependencies/integration:
- Deeply coupled to `struct net_device`, `net_device_ops`, `rtnl_link_ops`, `rtnl_af_ops`, devlink, DPLL, XDP, bridge, SR-IOV VF APIs, per-net namespace APIs, and netlink core.
- Acts as the central integration layer between userspace netlink clients and driver/subsystem callbacks like `ndo_set_vf_*`, `ndo_fdb_*`, `ndo_bridge_*`, `ndo_mdb_*`, `ops->newlink/changelink/dellink`, `af_ops->fill/set_*`.
- Registers per-net rtnetlink sockets in `rtnetlink_net_init()` and initial handler table in `rtnetlink_init()`.

Risks:
- Large partial-commit surface in `do_setlink()`: many setters run sequentially; on later failure it warns that interface state may already be inconsistent.
- Buffer-sizing correctness is critical: `if_nlmsg_size()` and `if_nlmsg_stats_size()` must stay in sync with fill functions; `-EMSGSIZE` is treated as a kernel bug in several paths.
- Locking is subtle: RTNL, per-net RTNL, SRCU, RCU, and `pernet_ops_rwsem` interact; `__rtnl_unlock()` explicitly guards against `net_todo_list` deadlock scenarios.
- ABI stability matters: legacy parsing hacks for old iproute2 are preserved in dump paths, and policy strictness differs between strict/non-strict modes.
- Bulk delete support is explicitly gated by `RTNL_FLAG_BULK_DEL_SUPPORTED`; missing flag returns protocol-level refusal.

Study notes:
- Read in layers: handler registration/dispatch, link object lifecycle, netlink encode/decode, then bridge/FDB/MDB/stats extensions.
- Track where callbacks cross subsystem boundaries: `rtnl_link_ops`, `rtnl_af_ops`, `net_device_ops`.
- The per-attribute policy tables are the fastest way to understand accepted userspace ABI.

## `sources/bpf-next/net/core/scm.c`
Purpose: socket control-message (`SCM_*`) send/receive support, especially credential passing, file-descriptor passing, security labels, and pidfd delivery for Unix sockets.

Important symbols/configuration:
- Credential validation: `scm_check_creds()` only allows credentials the caller could legitimately assume.
- FD passing: `scm_fp_copy()`, `scm_detach_fds()`, `scm_fp_dup()`, `__scm_destroy()`.
- Send-side parser: `__scm_send()` handles `SCM_RIGHTS` and `SCM_CREDENTIALS`.
- Receive-side helpers: `put_cmsg()`, `put_cmsg_notrunc()`, timestamp helpers, `scm_recv()`, `scm_recv_unix()`.
- PID/pidfd flow: `scm_replace_pid()` stores sender pid state; `scm_pidfd_recv()` creates and installs a pidfd when `sk->sk_scm_pidfd` is enabled.
- Security integration under `CONFIG_SECURITY_NETWORK`: `scm_passec()` adds `SCM_SECURITY`.

Dependencies/integration:
- Depends on VFS file lifetime (`fget_raw`, `fput`, `get_file`), user credentials/namespaces, pidfs/pidfd, LSM secctx conversion, Unix socket helpers, compat cmsg paths, and `io_uring` rejection.
- `SCM_RIGHTS` is restricted here to `PF_UNIX` sockets via `sock->ops->family`.
- Works with `struct scm_cookie` as the cross-layer container passed between protocol code and generic SCM helpers.

Risks:
- FD passing is security-sensitive: reference leaks, truncation, and unauthorized credential spoofing are all guarded here.
- `scm_fp_copy()` rejects `io_uring` files explicitly; that is a hard policy choice worth remembering when debugging ancillary-data failures.
- `put_cmsg()` truncates by setting `MSG_CTRUNC` instead of failing in some cases; callers needing all-or-nothing behavior must use `put_cmsg_notrunc()`.
- `scm_detach_fds()` assumes userspace control buffers; kernel callers are warned off.
- Pidfd emission can allocate/install a new fd during receive, so failures can be due to fd-table pressure, not just socket logic.

Study notes:
- Separate send-time parsing from receive-time formatting; they are intentionally asymmetric.
- Watch `msg->msg_control_is_user` and `MSG_CMSG_COMPAT`; many branches exist only for ABI/layout handling.
- The lifetime model is “collect refs on send, transfer/install on receive, then destroy cookie state.”

## `sources/bpf-next/net/core/secure_seq.c`
Purpose: generate per-flow TCP initial sequence numbers and ephemeral-port hash material using SipHash and a one-time secret.

Important symbols/configuration:
- Global secret: `static siphash_aligned_key_t net_secret`, initialized once by `net_secret_init()` via `net_get_random_once()`.
- Time component: `seq_scale()` mixes real time into TCP ISNs, approximating RFC 793-style monotonic advancement.
- IPv6: `secure_tcpv6_seq_and_ts_off()`, `secure_ipv6_port_ephemeral()`.
- IPv4: `secure_tcp_seq_and_ts_off()`, `secure_ipv4_port_ephemeral()`.
- Port shuffling cadence: `EPHEMERAL_PORT_SHUFFLE_PERIOD` (`10 * HZ`).

Dependencies/integration:
- Uses SipHash helpers, `ktime_get_real_ns()`, `jiffies`, and per-net TCP timestamp config (`net->ipv4.sysctl_tcp_timestamps`).
- Exports are consumed by TCP/port-selection code elsewhere; this file only provides hash/sequence primitives.

Risks:
- Secret is process-global in this compilation unit, not per-netns; sequence/ephemeral behavior is therefore system-wide from what is visible here.
- IPv6 TCP timestamp disabling checks `net->ipv4.sysctl_tcp_timestamps`; that cross-family field use is deliberate in code but worth verifying when tracing behavior.
- Ephemeral-port outputs depend on `jiffies / PERIOD`, so behavior changes on a coarse schedule, not per-connection randomness alone.

Study notes:
- The core distinction is `hash64` generation first, then optional timestamp-offset zeroing, then `seq_scale()` for TCP sequence values.
- IPv4 uses `siphash_3u32`/`4u32`; IPv6 hashes a packed aligned struct because addresses are 128-bit.

## `sources/bpf-next/net/core/selftests.c`
Purpose: generic PHY/MAC loopback selftest helpers used by networking drivers, centered on constructing synthetic Ethernet/IPv4/TCP/UDP packets and validating their looped-back reception.

Important symbols/configuration:
- Packet builder: `net_test_get_skb()` creates Ethernet + IPv4 + TCP/UDP + `netsfhdr` test frames, with optional padding to `max_size` and optional bad TCP checksum injection.
- Validation path: `net_test_loopback_validate()` checks MAC addresses, protocol, destination port, magic, packet id, and checksum handling result.
- Test executor: `__net_test_loopback()` registers a temporary `packet_type`, transmits with `dev_direct_xmit()`, and waits for completion.
- Test cases: carrier presence, PHY presence, PHY loopback enable/disable, UDP, MTU-sized UDP, TCP, and bad-checksum TCP.
- Public API: `net_selftest()`, `net_selftest_get_count()`, `net_selftest_get_strings()`.

Dependencies/integration:
- Uses `phy_loopback()`, `dev_direct_xmit()`, packet taps via `dev_add_pack()/dev_remove_pack()`, checksum helpers (`tcp_v4_check`, `udp4_hwcsum`, `skb_checksum_help`), and ethtool test reporting.
- Intended as a common library for drivers exposing ethtool offline selftests.

Risks:
- `net_test_next_id` is a module-global `u8`; IDs wrap after 255 and are not synchronized, so concurrent/self-overlapping test sessions could confuse matching.
- Validation accepts bad-TCP-checksum loopback if the stack does not mark it `CHECKSUM_UNNECESSARY`; hardware may also drop such frames and yield `-ETIMEDOUT`, which is treated as an informative outcome by the test comment.
- The validator has VLAN-awareness only via `tpriv->double_vlan` offset adjustment visible here; any other encapsulation is out of scope.
- Offline-only enforcement is strict: `net_selftest()` rejects non-`ETH_TEST_FL_OFFLINE`.

Study notes:
- The custom `netsfhdr` marker is the anchor for matching received packets to generated tests.
- The bad-checksum TCP test is especially useful for RX checksum offload debugging; its comment documents expected interpretations clearly.

## `sources/bpf-next/net/core/skb_fault_injection.c`
Purpose: fault-injection hook for forcing skb head reallocation, with optional filtering by device name and debugfs/boot-parameter control.

Important symbols/configuration:
- Global state: `skb_realloc` with `fault_attr`, `devname`, and `filtered` flag.
- Decision point: `should_fail_net_realloc_skb()` checks optional device-name filter and generic fault-injection policy.
- Injection hook: `skb_might_realloc()` calls `pskb_expand_head(skb, 0, 0, GFP_ATOMIC)` when failure should be simulated.
- Boot param: `__setup("fail_skb_realloc=", fail_skb_realloc_setup)`.
- Debugfs: `fail_skb_realloc_debugfs()` creates fault-injection controls plus `devname` file.

Dependencies/integration:
- Built on the generic fault-injection framework and debugfs.
- Exported `skb_might_realloc()` is a lightweight call site hook for network code that wants to exercise reallocation-sensitive paths.
- `ALLOW_ERROR_INJECTION(should_fail_net_realloc_skb, TRUE)` marks the predicate for error-injection tooling.

Risks:
- `should_fail_net_realloc_skb()` dereferences `skb->dev`; callers must only use the hook when `skb->dev` is valid.
- `skb_might_realloc()` ignores `pskb_expand_head()` failure; the point is perturbation/testing, not guaranteed transformation.
- Device filtering is exact `strncmp(..., IFNAMSIZ)` after `strim()`, so subtle naming mismatches disable filtering silently.

Study notes:
- This file is small but ABI/tooling-relevant: boot arg name, debugfs node names, and exported symbol behavior are the public surface.
- Read it together with fault-injection users to see where forced head reallocation is meant to expose latent skb pointer/offset bugs.
