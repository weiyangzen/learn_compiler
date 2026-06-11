# Research: sources/bpf-next/net/key/af_key.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/key/af_key.c`
- Purpose: kernel PF_KEYv2 socket implementation that bridges userland key managers to the XFRM/IPsec subsystem. It parses SADB messages, maps them to `xfrm_state`/`xfrm_policy`, emits async notifications, and supports dumps, flushes, migration, and NAT-T metadata.
- Important symbols: `struct pfkey_sock` holds per-socket dump state and registration flags; `pfkey_funcs[]` dispatches SADB message types; `pfkeyv2_mgr` registers PF_KEY as an `xfrm_mgr`; `pfkey_process()` is the main request path after `pfkey_sendmsg()` validation; `__pfkey_xfrm_state2msg()` and `pfkey_msg2xfrm_state()` are the core ABI translators.
- Configuration/dependencies: depends heavily on `net/xfrm.h`, PF_KEY/SADB ABI structs from `linux/pfkeyv2.h`, network namespaces via `pfkey_net_id`, and optionally `CONFIG_PROC_FS` and `CONFIG_NET_KEY_MIGRATE`.
- Integration role: this file is effectively the PF_KEY compatibility/control plane for XFRM. It registers the `PF_KEY` socket family, per-net socket tracking, `/proc/net/pfkey`, and XFRM callbacks for SA/policy events, acquire, compile-policy, NAT mapping, and migration.
- Risks: parser correctness is critical because `parse_exthdrs()` and the many `verify_*` helpers gate kernel state creation from raw socket input; dump lifecycle is stateful and lock-sensitive (`dump_lock`, RCU, receive-buffer backpressure); multiple paths mix per-net locking, socket lifetime, and async notification; PF_KEY is explicitly deprecated here and scheduled for removal in 2027.
- Study notes: trace request flow as `pfkey_sendmsg()` -> `pfkey_get_base_msg()` -> `pfkey_process()` -> handler in `pfkey_funcs[]`. For SA/policy encoding, compare `pfkey_xfrm_state2msg()` with `pfkey_msg2xfrm_state()` and `pfkey_xfrm_policy2msg()` with `pfkey_spdadd()`.
