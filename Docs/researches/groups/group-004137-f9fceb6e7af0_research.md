## `sources/bpf-next/net/sctp/sm_make_chunk.c`
Purpose: this is the SCTP chunk construction and protocol-parameter processing layer. It builds outbound control/data chunks, serializes INIT/INIT-ACK/cookie/auth/reconfig/ADDIP payloads, reconstructs associations from cookies, validates inbound INIT/ASCONF/RE-CONFIG parameters, and mutates association state from parsed parameters.

Important symbols/configuration:
- Core allocators/builders: `_sctp_make_chunk()`, `sctp_make_control()`, `sctp_make_data()`, `sctp_addto_chunk()`, `sctp_addto_param()`, `sctp_chunkify()`.
- Handshake/control emitters: `sctp_make_init()`, `sctp_make_init_ack()`, `sctp_make_cookie_echo()`, `sctp_make_cookie_ack()`, `sctp_make_abort*()`, `sctp_make_op_error*()`, `sctp_make_auth()`.
- Reliability/congestion emitters: `sctp_make_sack()`, `sctp_make_shutdown*()`, `sctp_make_cwr()`, `sctp_make_ecne()`, `sctp_make_heartbeat*()`, `sctp_make_pad()`, `sctp_make_fwdtsn()`, `sctp_make_ifwdtsn()`.
- Address/reconfiguration emitters: `sctp_make_asconf*()`, `sctp_make_strreset_*()`, `sctp_make_reconf()`.
- Cookie path: `sctp_pack_cookie()` serializes `asoc->c`, peer INIT, and raw address list into a signed cookie; `sctp_unpack_cookie()` validates MAC, tag/port match, expiry, then recreates an association.
- Parameter validation/processing: `sctp_verify_init()`, `sctp_verify_param()`, `sctp_process_init()`, `sctp_process_param()`, `sctp_verify_asconf()`, `sctp_process_asconf()`, `sctp_verify_reconf()`.
- Feature gates are driven by endpoint/socket/network flags visible here: `ecn_enable`, `prsctp_enable`, `asconf_enable`, `reconf_enable`, `intl_enable`, `auth_enable`, `cookie_auth_enable`, `addip_noauth`, `cookie_preserve_enable`, IPv6-only socket checks.

Dependencies:
- Heavy coupling to SCTP core types and helpers from `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`: associations, transports, address families, tsn maps, stream state, auth helpers, outqueue-facing chunk ownership.
- Linux skb/memory primitives: `alloc_skb`, `skb_put*`, `skb_tail_pointer`, `kmalloc/kzalloc/kmemdup`, refcount helpers.
- Crypto/auth support: `hmac_sha256`, `crypto_memneq`, shared-key reference management in control chunk destructor.
- Network byte-order conversions and address-family callbacks are pervasive and correctness-critical.

Integration role:
- This file is the serializer/deserializer boundary between SCTP state machine logic and wire-format chunks.
- State functions can request outbound packets by calling these constructors; side-effect processing later queues/transmits the returned `sctp_chunk`.
- Inbound INIT/COOKIE/ASCONF/RE-CONFIG handling depends on this file to turn raw TLVs into validated association capability/state updates.
- Cookie packing/unpacking is central to stateless handshake setup and collision recovery.

Risks:
- Length/padding correctness is delicate: `sctp_addto_chunk()` pads to 4-byte alignment, `sctp_addto_param()` does not. Callers must know which semantic they need.
- Several routines assume prevalidated structure lengths and types; misuse outside the normal verify-before-process path could corrupt parsing/state.
- Cookie reconstruction trusts serialized association fields after MAC/tag/port/expiry checks; any mismatch between packed layout and future structure evolution is high risk.
- Feature negotiation is interdependent: ADDIP without AUTH, AUTH random/HMAC/chunk parameter lengths, and supported extensions all have abort/error behavior that is easy to regress.
- Memory/error paths are numerous and sometimes partially side-effectful, especially around INIT/INIT-ACK, auth parameter duplication, and ASCONF response handling.

Study notes:
- Read in layers: chunk allocation primitives, handshake builders, cookie pack/unpack, INIT verify/process, then ASCONF/RE-CONFIG paths.
- Track where fields stay in network order versus host order; this file intentionally stores many INIT parameters in network order until later assignment.
- The repeated “reply to same transport/source” logic is a core SCTP multihoming rule implemented across many constructors.
- `sctp_make_sack()` and `sctp_chunk_assign_ssn/tsn()` are key for understanding reliability sequencing.

## `sources/bpf-next/net/sctp/sm_sideeffect.c`
Purpose: this is the SCTP state machine side-effect executor. It interprets command sequences emitted by state functions, performs timer-driven event injection, updates association/transport runtime state, queues outbound chunks/messages, and delivers ULP notifications.

Important symbols/configuration:
- Top-level engine: `sctp_do_sm()` looks up a state handler, runs it, then feeds its `sctp_cmd_seq` into `sctp_side_effects()` and `sctp_cmd_interpreter()`.
- Timer entrypoints: `sctp_generate_t3_rtx_event()`, `sctp_generate_timeout_event()`, per-timeout wrappers (`t1_init`, `t1_cookie`, `t2_shutdown`, `t4_rto`, `t5_shutdown_guard`, `autoclose`, `sack`), plus transport timers (`heartbeat`, `proto_unreach`, `reconf`, `probe`).
- ACK/congestion helpers: `sctp_gen_sack()`, `sctp_do_ecn_ce_work()`, `sctp_do_ecn_ecne_work()`, `sctp_do_ecn_cwr_work()`.
- Failure/recovery helpers: `sctp_do_8_2_transport_strike()`, `sctp_cmd_init_failed()`, `sctp_cmd_assoc_failed()`, `sctp_cmd_transport_on()`, `sctp_cmd_process_sack()`, `sctp_cmd_process_operr()`.
- State and lifecycle helpers: `sctp_cmd_new_state()`, `sctp_cmd_delete_tcb()`, `sctp_cmd_setup_t2()`, `sctp_cmd_setup_t4()`, `sctp_cmd_send_msg()`.
- `sctp_timer_events[]` maps timeout ids to timer callbacks; `NULL` entries correspond to timers handled elsewhere per-transport.

Dependencies:
- Depends on state-table lookup and command production from the SCTP SM layer: `sctp_sm_lookup_event()`, command verbs, subtype/event enums.
- Deeply coupled to association/transport/outqueue/ULP subsystems: `sctp_outq_*`, `sctp_retransmit*`, `sctp_transport_*`, `sctp_ulpevent_make_*`, `stream.si` callbacks.
- Uses Linux timer and socket locking primitives: `timer_container_of`, `mod_timer`, `timer_reduce`, `timer_delete`, `bh_lock_sock`, `sock_owned_by_user`.
- Uses network namespace SCTP tunables such as `pf_enable` and transport thresholds (`pathmaxrxt`, `pf_retrans`, `ps_retrans`).

Integration role:
- This file is the execution half of the SCTP state machine pattern: state handlers decide “what should happen” by emitting commands; this file makes those effects real.
- It is the bridge between protocol-state transitions and kernel subsystems: timers, retransmission, queue corking/uncorking, socket wakeups, and user-visible notifications.
- It centralizes response chunk generation by invoking constructors from `sm_make_chunk.c` such as `sctp_make_init_ack()`, `sctp_make_cookie_echo()`, `sctp_make_shutdown()`, and `sctp_make_cwr()`.

Risks:
- Command ordering matters heavily. Local corking, association replacement/deletion, timer holds/puts, and queued replies can leak or misfire if a new command is inserted incorrectly.
- Timer reference management is subtle: many start/stop paths explicitly hold/put association or transport refs depending on whether `mod_timer`/`timer_delete` changed ownership.
- Socket-lock retry behavior (`sock_owned_by_user`) reschedules timers with short delays; bugs here can create timer storms or missed progress.
- `sctp_cmd_interpreter()` has large switch-based control flow with mixed concerns; regressions can arise from interactions between retransmit, state changes, and cleanup-on-error logic.
- `sctp_cmd_process_operr()` walks `chunk->skb->data`/`chunk_end` directly; correctness depends on prior parsing/layout guarantees.

Study notes:
- Read `sctp_do_sm()` first, then `sctp_side_effects()`, then the big `sctp_cmd_interpreter()` switch to understand the architecture.
- The most important runtime themes are: delayed SACK policy, timeout-to-event conversion, transport strike/error accounting, and how reply chunks are corked into the outqueue.
- `sctp_cmd_new_state()` is the key place where SCTP association state propagates into socket-visible state and wakeups.
- For debugging behavior, the `debug_pre_sfn/debug_post_sfn/debug_post_sfx` traces show the intended control flow boundary between state function and side effects.
