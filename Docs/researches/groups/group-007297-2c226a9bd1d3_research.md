## `sources/lttng-modules/include/instrumentation/events/regulator.h`
- Purpose: defines LTTng tracepoints for regulator lifecycle and voltage-setting activity.
- Important symbols: `TRACE_SYSTEM regulator`; event classes `regulator_basic`, `regulator_range`, `regulator_value`; instances such as `regulator_enable`, `regulator_disable`, `regulator_set_voltage`, `regulator_set_voltage_complete`.
- Data captured: always the regulator `name`; optionally `min`/`max` voltage range or a single `val`.
- Dependencies: `lttng/tracepoint-event.h`, `linux/ktime.h`, and `lttng/define_trace.h`.
- Integration role: thin compatibility layer mapping kernel regulator events into CTF fields with minimal duplication via event classes.
- Risks/study notes: very small surface; comment guard trailer says `_TRACE_POWER_H`, which looks stale but only affects comment readability. `ktime.h` is included but not used in the visible code.

## `sources/lttng-modules/include/instrumentation/events/rpc.h`
- Purpose: exposes SUNRPC task/client tracing across kernel-version-specific ABI changes.
- Important symbols: helper `lttng_get_clid()`, event classes `rpc_task_status`, `rpc_task_running`, `rpc_task_queued`, and events `rpc_call_status`, `rpc_bind_status`, `rpc_connect_status`, `rpc_task_begin`, `rpc_task_sleep`, `rpc_task_wakeup`.
- Version/config logic: signatures flip between `struct rpc_task *` and `const struct rpc_task *`; `rpc_connect_status` changes shape across `<4.17`, `4.17+`, and `5.0+`; queued/running events also change before/after `4.17`.
- Dependencies: `linux/sunrpc/sched.h`, `linux/sunrpc/clnt.h`, kernel version macros, `rpc_qname(q)`, task fields like `tk_pid`, `tk_status`, `tk_runstate`, `tk_flags`, `tk_timeout`.
- Integration role: keeps LTTng probe ABI aligned with upstream RPC tracepoint prototypes while normalizing output fields like `client_id` through `lttng_get_clid()`.
- Risks/study notes: heavy compile-time branching means kernel backport ranges matter; `lttng_get_clid()` treats missing clients as `-1`, so negative IDs are overloaded as error/missing state.

## `sources/lttng-modules/include/instrumentation/events/rpm.h`
- Purpose: traces runtime PM internal operations and integer return sites.
- Important symbols: event class `rpm_internal`; instances `rpm_suspend`, `rpm_resume`, `rpm_idle`; standalone event `rpm_return_int`.
- Data captured: `dev_name(dev)`, PM state counters/flags (`usage_count`, `disable_depth`, `runtime_auto`, `request_pending`, `irq_safe`, `child_count`), plus `flags`, return `ret`, and instruction pointer `ip`.
- Dependencies: `struct device`, `dev->power` fields, `atomic_read`, `dev_name`, `linux/ktime.h`, LTTng tracepoint headers.
- Integration role: instruments runtime PM paths with detailed per-device state snapshots useful for debugging PM reference leaks or unexpected suspend/resume behavior.
- Risks/study notes: dereferences deep `dev->power` fields directly, so correctness depends on upstream field stability; `ktime.h` is included but not visibly used here.

## `sources/lttng-modules/include/instrumentation/events/sched.h`
- Purpose: large scheduler instrumentation header mirroring many upstream `sched` tracepoints while compensating for kernel API drift.
- Important symbols: `LTTNG_MAX_PID_NS_LEVEL`; helper `__trace_sched_switch_state()` with four version-specific implementations; optional enum `task_state`; major events include `sched_waking`, `sched_wakeup`, `sched_switch`, `sched_migrate_task`, `sched_process_fork`, `sched_process_exec`, `sched_stat_*`, `sched_pi_setprio`.
- Version/config logic: extensive branching around `5.18+` `sched_switch` signature, `6.16+` `sched_process_exit`, `6.8+` `sched_stat_runtime`, `4.12+` `sched_pi_setprio`, and `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM`.
- Dependencies: scheduler/task internals (`task_struct`, `task_cpu`, `task_pid`, `task_active_pid_ns`, `task_state_index`, `__task_state_index`, `current`, `pid_namespace`), plus `linux/binfmts.h` for exec tracing.
- Integration role: core execution-flow observability for LTTng, especially context switches, wakeups, PID namespace-aware forks, and latency accounting.
- Risks/study notes: this file is compatibility-critical and easy to break with upstream field/prototype changes; fork tracing uses local storage for virtual TIDs and namespace levels, so understanding `TP_locvar`/`TP_code_pre` is important when studying generated probe code.

## `sources/lttng-modules/include/instrumentation/events/scsi.h`
- Purpose: defines SCSI command dispatch/completion/error-handling tracepoints and local symbolic pretty-printers for command/status decoding.
- Important symbols: compatibility macro `show_opcode_name(val)` with multiple kernel-version variants; helper symbol printers for host/driver/msg/status/protection op bytes; events `scsi_dispatch_cmd_start`, `scsi_dispatch_cmd_error`, `scsi_dispatch_cmd_done`, `scsi_dispatch_cmd_timeout`, `scsi_eh_wakeup`.
- Version/config logic: `show_opcode_name` is conditionally replaced or expanded depending on kernel version; `6.15+` defers to upstream definition.
- Dependencies: `scsi/scsi_cmnd.h`, `scsi/scsi_host.h`, `linux/trace_seq.h`, SCSI helpers `scsi_sg_count`, `scsi_prot_sg_count`, `scsi_get_prot_op`, and external parser declaration `scsi_trace_parse_cdb`.
- Integration role: bridges raw SCSI command structures into trace payloads, including command descriptor block bytes, device address tuple, result code, and protection metadata.
- Risks/study notes: the opcode macro tables are long and version-sensitive; missing newer opcodes or mismatched upstream enum changes can reduce decode quality without breaking compilation.

## `sources/lttng-modules/include/instrumentation/events/signal.h`
- Purpose: traces signal generation and delivery, with compatibility handling for `siginfo` representation changes.
- Important symbols: macro `LTTNG_FIELDS_SIGINFO(info)`; events `signal_generate`, `signal_deliver`; legacy `<3.4` overflow events `signal_overflow_fail` and `signal_lose_info`.
- Version/config logic: `kernel_siginfo` vs `siginfo` split at `4.20+`; `signal_generate` prototype expands at `3.4+` to include `group` and `result`; old kernels keep queue overflow events.
- Dependencies: `linux/signal.h`, `linux/sched.h`, sentinel values like `SEND_SIG_NOINFO`, `SEND_SIG_PRIV`, optionally `SEND_SIG_FORCED`, and `k_sigaction`.
- Integration role: normalizes signal metadata into trace fields while safely handling non-pointer sentinel `info` cases.
- Risks/study notes: the siginfo macro is the key correctness point; it must not dereference pseudo-values like `SEND_SIG_NOINFO`. Semantic differences across kernel eras are encoded in macros rather than distinct event names.

## `sources/lttng-modules/include/instrumentation/events/skb.h`
- Purpose: instruments `sk_buff` free/consume paths and one data-copy path.
- Important symbols: optional enum `skb_drop_reason`; mapped events `kfree_skb -> skb_kfree`, `consume_skb -> skb_consume`; event `skb_copy_datagram_iovec`.
- Version/config logic: `kfree_skb` signatures vary from `(skb, location)` to `(skb, location, reason)` to `(skb, location, reason, rx_sk)`; `consume_skb` gains `location` on newer kernels; enum coverage differs for mainline vs RHEL backports.
- Dependencies: `linux/skbuff.h`, `linux/netdevice.h`, kernel-version macros, network-endian protocol field extraction from `skb->protocol`.
- Integration role: hooks packet lifecycle drop/free points and preserves raw addresses for correlation with network stack traces.
- Risks/study notes: enum definitions are partial snapshots of upstream `skb_drop_reason`; if kernels add reasons outside the listed set, trace decoding may become incomplete.

## `sources/lttng-modules/include/instrumentation/events/sock.h`
- Purpose: traces socket receive-queue pressure and protocol buffer-limit overruns.
- Important symbols: `sock_rcvqueue_full`, `sock_exceed_buf_limit`.
- Version/config logic: `sock_exceed_buf_limit` has three variants: `4.19+` includes `kind`, read/write mem accounting, and `refcount_read`; `4.15+` keeps a reduced form; older kernels read `prot->sysctl_rmem[0]` directly.
- Dependencies: `net/sock.h`, `struct sock`, `struct proto`, helpers `sk_get_rmem0`, `sk_get_wmem0`, `atomic_read`, `refcount_read`.
- Integration role: network memory-pressure visibility for per-socket and per-protocol throttling/debugging.
- Risks/study notes: relies on internal memory-accounting fields that have changed over time; version guards are central to keeping field access valid.

## `sources/lttng-modules/include/instrumentation/events/timer.h`
- Purpose: traces classic timers, hrtimers, and interval timers with extensive kernel-version compatibility.
- Important symbols: enum `hrtimer_mode`; helper macro `lttng_ktime_get_tv64`; event class `timer_class`; timer events `timer_start`, `timer_expire_entry`, `timer_expire_exit`, `timer_cancel`; mapped hrtimer events `timer_hrtimer_init`, `timer_hrtimer_start`, `timer_hrtimer_expire_entry`, `timer_hrtimer_expire_exit`, `timer_hrtimer_cancel`; mapped itimer events `timer_itimer_state`, `timer_itimer_expire`.
- Version/config logic: timer start/expire signatures change in `6.8+` and `5.2+`; hrtimer start prototype changes in `4.16+`; itimer payload types change at `4.11+` and `5.5+`.
- Dependencies: `linux/hrtimer.h`, `linux/timer.h`, `jiffies`, `HZ`, `pid_nr`, `hrtimer_get_expires`, `hrtimer_get_softexpires`.
- Integration role: provides latency/runtime observability across three timer subsystems while preserving function pointers and expiry timestamps.
- Risks/study notes: comments note timer pointer lifetime hazards after callback return; some events intentionally avoid dereferencing potentially stale timer objects.

## `sources/lttng-modules/include/instrumentation/events/udp.h`
- Purpose: traces UDP receive-queue failures with different fidelity depending on kernel support.
- Important symbols: optional enum `lttng_sk_family`; event `udp_fail_queue_rcv_skb`.
- Version/config logic: `6.10+`/selected RHEL kernels use `(rc, sk, skb)` and expose source/dest ports plus family; older kernels only expose `(rc, sk)` and local port `inet_num`.
- Dependencies: `linux/udp.h`, `udp_hdr(skb)`, `ntohs`, `inet_sk(sk)`, socket family constants `AF_INET`/`AF_INET6`.
- Integration role: compatibility wrapper around UDP drop/error instrumentation, with explicit note that richer IP header fields are not extracted here.
- Risks/study notes: newer path intentionally omits source/destination IPs even though upstream may provide them; consumers needing full packet context should correlate with `net` tracepoints.

## `sources/lttng-modules/include/instrumentation/events/v4l2.h`
- Purpose: traces V4L2 buffer enqueue/dequeue operations.
- Important symbols: event class `v4l2_class`; instances `v4l2_dqbuf` and `v4l2_qbuf`.
- Version/config logic: timestamp extraction switches from `timeval_to_ns(&buf->timestamp)` to `v4l2_buffer_get_timestamp(buf)` at `5.6+`.
- Dependencies: `struct v4l2_buffer`, its `timecode` subfields, and LTTng tracepoint headers.
- Integration role: captures per-buffer metadata needed to study multimedia queueing behavior, sequence numbers, and timing.
- Risks/study notes: no additional includes are shown here, so this header assumes required V4L2 types/macros are already reachable through surrounding build context.

## `sources/lttng-modules/include/instrumentation/events/workqueue.h`
- Purpose: traces workqueue queuing, activation, and execution.
- Important symbols: event class `workqueue_work`; events `workqueue_queue_work`, `workqueue_activate_work`, `workqueue_execute_start`, `workqueue_execute_end`.
- Version/config logic: `workqueue_queue_work` changes `req_cpu` type from `unsigned int` to `int` at `5.19+`; `workqueue_execute_end` gains explicit `function` parameter at `5.6+`, otherwise reuses the simple work-only class.
- Dependencies: `linux/workqueue.h`, `work_struct`, `pool_workqueue`, `work_func_t`, and `work->func`.
- Integration role: lets LTTng reconstruct work item lifecycle and match queue time against execution time.
- Risks/study notes: most fields are pointer identities rather than resolved names, so higher-level symbolization is needed downstream for human-readable analysis.

## `sources/lttng-modules/include/instrumentation/events/writeback.h`
- Purpose: large writeback/inode dirtying instrumentation layer with many kernel-version-specific field adaptations.
- Important symbols: helper `lttng_bdi_dev_name()`; macro `show_inode_state(state)`; page/folio dirtying events; dirty inode/write inode/writeback work classes; global dirty-state, dirty-rate limiting, `balance_dirty_pages`, congestion wait, and single-inode writeback events.
- Version/config logic: extensive branching for `bdi_dev_name` export availability (`5.7+`), `folio` vs `page` (`5.16+`/`5.2+`), `inode_state_read_once()` (`6.19+`), `for_reclaim` removal (`6.17+`), global page-state APIs, and evolving `balance_dirty_pages` prototypes (`6.14.2+`, `6.15+`).
- Dependencies: `linux/backing-dev.h`, `linux/writeback.h`, `inode_to_bdi`, page-state helpers, `global_dirty_limit`, `current->nr_dirtied_pause`, optional `CONFIG_CGROUP_WRITEBACK`.
- Integration role: central compatibility surface for filesystem writeback telemetry, carefully avoiding unexported symbols on older kernels.
- Risks/study notes: this file is highly sensitive to upstream MM/writeback churn; comments explicitly document ABI/export traps. `show_inode_state` is maintained partly to force compiler warnings if upstream changes the valid flags set.

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_integers.h`
- Purpose: auto-generated ARM 32-bit syscall tracepoint definitions and syscall-number tables for integer-only syscall arguments.
- Important symbols: `CREATE_SYSCALL_TABLE` split; `SC_ENTER` split between entry and exit probe generation; base no-arg class `syscalls_noargs`; hundreds of `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions; `TRACE_SYSCALL_TABLE(...)` mappings in table mode.
- Configuration/dependencies: includes `linux/syscalls.h`, `arm-32-syscalls_integers_override.h`, and `syscalls_integers_override.h`; override macros suppress generated definitions or table entries when custom handling exists.
- Integration role: generated backbone for syscall tracing, pairing symbolic syscall names with prototypes, CTF fields, syscall numbers, and argument counts for ARM EABI-like 32-bit ABI support.
- Risks/study notes: generated code should not be hand-edited; correctness depends on override headers for exceptional ABI cases. Entry/exit macros such as `sc_exit`, `sc_in`, and `sc_inout` are assumed to be provided elsewhere.

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_integers_override.h`
- Purpose: patches the auto-generated ARM 32-bit syscall set for ABI quirks and config-dependent syscall availability.
- Important symbols: `OVERRIDE_*` / `OVERRIDE_TABLE_*` masks for `CONFIG_UID16` absence; custom syscall events for `arm_fadvise64_64`, `sync_file_range2`, and `mmap2`; corresponding table overrides in `CREATE_SYSCALL_TABLE` mode.
- Endianness logic: little- vs big-endian branches rebuild 64-bit `loff_t` arguments from paired 32-bit halves in the correct order.
- Dependencies: `__BYTE_ORDER`, `CONFIG_UID16`, LTTng syscall tracepoint macros, and the generated header that includes this override file.
- Integration role: ensures ARM-specific packed-argument syscalls are traced with correct argument reconstruction rather than naive generated prototypes.
- Risks/study notes: this file is the critical exception path for 64-bit argument ABI correctness on 32-bit ARM; mistakes here would silently produce wrong offsets/lengths in traces.
