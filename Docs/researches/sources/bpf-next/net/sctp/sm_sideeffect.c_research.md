# Research: sources/bpf-next/net/sctp/sm_sideeffect.c

Source group: `group-004137-f9fceb6e7af0`
Grouped report: `Docs/researches/groups/group-004137-f9fceb6e7af0_research.md`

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
