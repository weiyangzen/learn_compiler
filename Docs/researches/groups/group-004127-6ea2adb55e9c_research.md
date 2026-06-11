## `sources/bpf-next/net/rxrpc/local_event.c`
- Purpose: handles local endpoint VERSION traffic. `rxrpc_gen_version_string()` formats a fixed 65-byte `"linux-<UTS_RELEASE> AF_RXRPC"` banner; `rxrpc_send_version_request()` builds a `rxrpc_wire_header` reply from `rxrpc_skb(skb)->hdr`, extracts the peer address with `rxrpc_extract_addr_from_skb()`, and sends via `kernel_sendmsg(local->socket, ...)`.
- Integration/risk/study: depends on `struct rxrpc_local`, skb private metadata, and tracepoints. The reply mirrors epoch/cid/callNumber/serviceId from the received packet and flips `RXRPC_CLIENT_INITIATED` from the requester. Notable detail: it sends `sizeof(rxrpc_version_string)`, so the wire payload includes the full fixed buffer, not `strlen()`.

## `sources/bpf-next/net/rxrpc/local_object.c`
- Purpose: owns local endpoint lifecycle, socket creation, lookup, reference management, and teardown. Key pieces are `rxrpc_local_cmp_key()` for address identity, `rxrpc_open_socket()` for UDP tunnel setup plus I/O thread start, and `rxrpc_lookup_local()` for lookup-or-create under `rxnet->local_mutex`.
- Integration/risk/study: depends on UDP tunnel hooks (`setup_udp_tunnel_sock`, `rxrpc_encap_rcv`, `rxrpc_encap_err_rcv`), namespace state, RCU, refcounts, and an `active_users` counter distinct from object refs. Service IDs intentionally do not participate in the lookup key, so conflicting service binds return `-EADDRINUSE`; shutdown is split across `rxrpc_unuse_local()`, `rxrpc_destroy_local()`, and RCU free, which makes lifetime auditing important.

## `sources/bpf-next/net/rxrpc/misc.c`
- Purpose: exports module-global RxRPC tuning knobs: `rxrpc_max_backlog`, `rxrpc_soft_ack_delay`, `rxrpc_idle_ack_delay`, `rxrpc_rx_window_size`, `rxrpc_rx_mtu`, `rxrpc_rx_jumbo_max`, and optional `rxrpc_inject_rx_delay`.
- Integration/risk/study: these values feed listen backlog, ACK scheduling, receive-window enforcement, and jumbo/PMTU advertisement elsewhere. They are simple globals rather than per-net/per-socket config, so behavior is system-wide for this code path.

## `sources/bpf-next/net/rxrpc/net_ns.c`
- Purpose: per-network-namespace bring-up/teardown. `rxrpc_init_net()` seeds `rxnet->epoch`, initializes call/connection/local/peer containers, timers, work items, and `/proc/net/rxrpc/*` entries; `rxrpc_exit_net()` stops timers/work and destroys calls, connections, peers, and locals.
- Integration/risk/study: `rxrpc_service_conn_reap_timeout()` and `rxrpc_peer_keepalive_timeout()` only queue work while `rxnet->live` is true. The exit path deletes the peer-keepalive timer twice because the worker may rearm it, so timer/work ordering is deliberate and worth preserving.

## `sources/bpf-next/net/rxrpc/oob.c`
- Purpose: implements out-of-band message delivery and response, primarily for security challenges. `rxrpc_notify_socket_oob()` queues OOB skbs with a monotonic `oob_id`, `rxrpc_add_pending_oob()` tracks response-needed skbs in an rb-tree, and `rxrpc_sendmsg_oob()` parses `SOL_RXRPC` cmsgs to drive `rxrpc_respond_to_oob()`.
- Integration/risk/study: depends on socket OOB queues, security ops (`sendmsg_respond_to_challenge`), and exported kernel helpers such as `rxrpc_kernel_query_oob()`, `rxrpc_kernel_dequeue_oob()`, and `rxrpc_kernel_reject_challenge()`. The pending tree assumes append-only ID growth with no wrap, and the userspace interface currently only supports responding to `RXRPC_OOB_CHALLENGE`.

## `sources/bpf-next/net/rxrpc/output.c`
- Purpose: central transmit path. It provides transport dispatch (`do_udp_sendmsg()`), ACK allocation/fill/send, DATA/jumbo packet preparation, ABORT/reject/keepalive sends, and RESPONSE transmission. Important stateful helpers include `rxrpc_tx_backoff()`, `rxrpc_set_keepalive()`, `rxrpc_begin_rtt_probe()`, `rxrpc_prepare_data_packet()`, and `rxrpc_send_data_packet()`.
- Integration/risk/study: tightly coupled to call/peer congestion, RTT, PMTU, and timer state; it uses shared per-local scratch buffers (`local->kvec`, `local->bvec`, `tx_alloc`). Study the ACK reason/request-ACK heuristics, PMTU probe padding with `ZERO_PAGE(0)`, and `-EMSGSIZE` handling carefully, because send-side failures directly mutate peer PMTU and call completion behavior.

## `sources/bpf-next/net/rxrpc/peer_event.c`
- Purpose: handles peer-directed asynchronous events: ICMP/errqueue processing, keepalive scheduling, and PMTU probing feedback. `rxrpc_input_error()` maps errqueue skbs to peers, `rxrpc_adjust_mtu()` shrinks peer MTU/data limits, `rxrpc_peer_keepalive_worker()` sends VERSION keepalives, and `rxrpc_input_probe_for_pmtud()` advances the PMTU search.
- Integration/risk/study: depends on peer hash lookup, call error-target lists, local-use refs, and the bucketed `peer_keepalive[]` scheduler in `struct rxrpc_net`. The address reconstruction in `rxrpc_lookup_peer_local_rcu()` is protocol-origin-sensitive, and PMTU state (`good/trial/bad/lost/pending`) is a compact state machine that will be easy to break with seemingly small changes.

## `sources/bpf-next/net/rxrpc/peer_object.c`
- Purpose: manages remote peer records. `rxrpc_peer_hash_key()`/`rxrpc_peer_cmp_key()` define identity, `rxrpc_lookup_peer()` does RCU lookup with lock-protected candidate insertion, `rxrpc_assess_MTU_size()` probes route MTU/header overhead, and the file also exports app-facing helpers for peer lookup, RTT, addresses, and app data.
- Integration/risk/study: peer identity includes the owning `local` pointer, so the same transport address on different locals becomes distinct peers. Route lookup failures leave conservative defaults; peer destruction is refcount+RCU based and `rxrpc_destroy_all_peers()` only reports leaks, which makes leak traces meaningful.

## `sources/bpf-next/net/rxrpc/proc.c`
- Purpose: `/proc/net/rxrpc` observability. It defines seq iterators and formatters for calls, connections, bundles, peers, locals, plus `rxrpc_stats_show()`/`rxrpc_stats_clear()` for counters.
- Integration/risk/study: depends on the namespace-owned lists/hash tables initialized in `net_ns.c` and on state/completion string tables. The iterators mix RCU, read locks, and ad hoc position encoding across hash buckets; `stats_clear()` zeroes some atomic arrays with `memset`, so readers should treat these proc stats as diagnostic rather than strongly synchronized telemetry.

## `sources/bpf-next/net/rxrpc/protocol.h`
- Purpose: defines the on-wire ABI: `struct rxrpc_wire_header`, `rxrpc_jumbo_header`, ACK payload/trailer, RxKAD challenge/response, and RxGK header/response, along with packet-type, flag, ACK-reason, CID-layout, and jumbo-size constants.
- Integration/risk/study: this header is the compatibility contract for all send/receive/security code in the subset. The packed layouts, shared flag bit `0x20` (`RXRPC_JUMBO_PACKET` vs `RXRPC_SLOW_START_OK`), and `RXRPC_JUMBO()` size math are especially important when reasoning about PMTU, checksum coverage, and subpacket parsing.

## `sources/bpf-next/net/rxrpc/recvmsg.c`
- Purpose: implements userspace `recvmsg()` and kernel receive helpers. `rxrpc_notify_socket()` queues calls for attention, `rxrpc_recvmsg_oob()` prioritizes OOB delivery, `rxrpc_recvmsg_data()` copies/verifies DATA skbs while advancing the receive window, and `rxrpc_kernel_recv_data()` exposes the same machinery to kernel services.
- Integration/risk/study: depends on call/socket queues, `call->user_mutex`, deferred security verification (`call->security->verify_packet`), and terminal-state cmsg generation in `rxrpc_recvmsg_term()`. The lock/ref choreography is subtle: socket lock, `recvmsg_lock`, and call mutex are deliberately handed off and reacquired, and partial packet consumption state lives on the call across invocations.

## `sources/bpf-next/net/rxrpc/rtt.c`
- Purpose: RTT/RTO estimation adapted from TCP. `rxrpc_rtt_estimator()` updates `srtt_us`, `mdev_us`, and `rttvar_us`; `rxrpc_set_rto()` applies clamping; `rxrpc_call_add_rtt()` records samples and updates peer-visible `recent_srtt_us`/`recent_rto_us`; `rxrpc_get_rto_backoff()` applies exponential backoff.
- Integration/risk/study: used by ACK/request-ACK logic, retransmission timers, and peer statistics. The implementation intentionally diverges from textbook explanations with hardcoded minima and Jacobson-style scaling; also note the commented-out `minmax_reset()` in `rxrpc_call_init_rtt()`, which suggests partially disabled min-RTT bookkeeping.

## `sources/bpf-next/net/rxrpc/rxgk.c`
- Purpose: implements YFS RxGK security end to end. It parses server-key descriptions, manages rolling per-connection transport-key contexts (`rxgk_get_key()`/`rxgk_rekey()`), allocates and secures tx buffers for PLAIN/AUTH/ENCRYPT modes, verifies incoming packets, and builds/parses RxGK CHALLENGE/RESPONSE messages with optional appdata.
- Integration/risk/study: depends on crypto_krb5, the key subsystem, RxGK KDF/helpers, OOB challenge delivery, and connection security locks. Major risk areas are rekey window management, XDR/authenticator packing, and the split between temporary crypto errors that should suppress aborts versus protocol errors that must abort; the `rxgk_yfs` ops table is the integration point consumed by `security.c`.

## `sources/bpf-next/net/rxrpc/rxgk_app.c`
- Purpose: provides application-specific RxGK token handling for the default YFS format. `rxgk_yfs_decode_ticket()` converts a decrypted ticket into the payload layout expected by `key_type_rxrpc`, and `rxgk_extract_token()` decrypts the outer token container using a server secret and then delegates ticket decoding.
- Integration/risk/study: depends on server-key lookup, skb bit-copying, token-cipher setup, and key instantiation. The code is pointer-arithmetic-heavy and has TODOs about using socket credentials/ownership rather than `current_cred()`, so auditability and privilege context are obvious study points.

## `sources/bpf-next/net/rxrpc/rxgk_common.h`
- Purpose: shared RxGK declarations. It defines `struct rxgk_context`, XDR rounding helpers, and inline skb decrypt/MIC-verify wrappers that translate crypto-library failures into RxGK error codes while updating secure-region offsets and lengths.
- Integration/risk/study: included by the RxGK core, app, and KDF files. The fixed 16-entry scatterlist scratch arrays and coarse error-code collapsing are practical constraints worth remembering when debugging fragmented skbs or protocol abort reasons.

## `sources/bpf-next/net/rxrpc/rxgk_kdf.c`
- Purpose: derives transport and usage keys for RxGK. `rxgk_derive_transport_key()` computes TK from connection identity and key number, `rxgk_set_up_ciphers()` derives AEAD/HMAC instances for client/server packet and response directions, `rxgk_generate_transport_key()` wraps allocation plus expiry/bytelife setup, and `rxgk_set_up_token_cipher()` builds the decryptor for response tokens.
- Integration/risk/study: depends on `crypto_krb5_*` KDF/encryption helpers and on connection role/security level. The usage constants (`RXGK_CLIENT_ENC_PACKET`, `...MIC...`, `...RESPONSE`, `...TOKEN`) are protocol-critical; an incorrect constant or client/server branch would silently break interoperability.

## `sources/bpf-next/net/rxrpc/rxkad.c`
- Purpose: implements classic RxKAD security. It prepares server DES keys, initializes per-connection `pcbc(fcrypt)` state, allocates/alines tx buffers, secures/verifies packets in PLAIN/AUTH/ENCRYPT modes, issues/responds to RxKAD challenges, and verifies server responses by decrypting tickets plus response bodies.
- Integration/risk/study: depends on legacy skcipher APIs, `key_type_rxrpc`, and server-key lookup from `security.c`. This is one of the most brittle areas: checksum chaining, 8-byte padding, manual ticket parsing, and the global pinned cipher (`rxkad_ci`/`rxkad_ci_req`) all deserve careful attention when studying correctness or side effects.

## `sources/bpf-next/net/rxrpc/rxperf.c`
- Purpose: an in-kernel AF_RXRPC test server. It opens a listening kernel socket on service 147/port 7009, precharges accepts, unmarshals a tiny perf protocol (`send`/`recv`/`rpc`), drains request data, sends zero-page replies plus a fixed magic-cookie trailer, and provisions a security keyring with RxKAD and optional RxGK server keys.
- Integration/risk/study: depends on kernel RxRPC server APIs, workqueues, keyrings, and crypto enctype discovery. It is explicitly test-only: fixed secrets, simple unmarshalling, and manual work/call lifecycle management are acceptable here but are not a model for production service code.

## `sources/bpf-next/net/rxrpc/security.c`
- Purpose: security glue/registry. It declares the compile-time `rxrpc_security_types[]` table, fans out init/exit across registered security modules, selects client call/connection security from key tokens, validates incoming packet `securityIndex`, and looks up server-side security keys in a bound service keyring.
- Integration/risk/study: this is the bridge between generic RxRPC flow and concrete security implementations (`rxrpc_no_security`, `rxkad`, `rxgk_yfs`). The key-description strings built in `rxrpc_look_up_server_security()` (`service:secidx[:kvno[:enctype]]`) are an implicit ABI with key creation code, so mismatches here will surface as authentication failures rather than compile-time errors.
