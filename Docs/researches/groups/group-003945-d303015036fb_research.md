## `sources/bpf-next/kernel/trace/rv/monitors/deadline/deadline.h`
Purpose/integration: shared helper header for deadline-family RV monitors; bridges sched-deadline tasks/servers, syscall policy changes, and DA/HA storage lifecycle.  
Symbols/config/deps: exports `rv_deadline` and `rv_ext_sched_class`; helpers include `should_skip_syscall_handle()`, `is_supported_type()`, `get_entity_id()`, `get_server_type()`, `extract_params()`, and, under `RV_MON_TYPE`, `get_server()`, `init_storage()`, `handle_newtask()`, `handle_exit()`. It depends on sched-deadline internals, syscall arg extraction, tracepoint-visible `sched_dl_entity`, and monitor DA helpers such as `da_create_storage()`/`da_get_target_by_id()`.  
Risks/study notes: server IDs are negative CPU-derived synthetic IDs, so monitor code must keep task/server namespaces disjoint; `get_server()` assumes the task is enqueued; syscall parsing intentionally ignores most of `sched_attr`; dummy syscall numbers suppress handlers on unsupported architectures.

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/Kconfig`
Purpose/integration: enables the `nomiss` deadline monitor as part of the deadline monitor collection.  
Symbols/config/deps: depends on `RV`, `HAVE_SYSCALL_TRACEPOINTS`, and `RV_MON_DEADLINE`; defaults `y`; selects `HA_MON_EVENTS_ID`, so it emits hybrid-automaton trace events keyed by object ID.  
Risks/study notes: the help text defines its semantic scope: deadline entities must complete before deadline, with documentation in `monitor_deadline.rst`; buildability is gated by syscall tracepoint availability.

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss.c`
Purpose/integration: implements a per-object hybrid automaton enforcing that deadline tasks/servers do not miss completion relative to replenishment/deadline behavior. It registers under parent `rv_deadline` and attaches to scheduler, syscall, task creation/exit, and deadline-specific tracepoints.  
Symbols/config/deps: key pieces are `deadline_thresh` module param, `DEADLINE_NS()`, HA callbacks `ha_get_env()`, `ha_verify_*()`, `ha_setup_invariants()`, and handlers for `sched_dl_*`, `sched_switch`, `sched_wakeup`, and `sys_enter`. It relies heavily on `deadline.h` helpers, `rv/ha_monitor.h`, generated `nomiss.h`, and DA helpers like `da_handle_event()`/`da_handle_start_run_event()`.  
Risks/study notes: correctness depends on mapping task/server runtime events into the right synthetic entity ID; `handle_sys_enter()` dynamically creates/resets monitor instances around policy transitions and can miss unsupported syscalls by design; comments note a deliberate abuse of `da_handle_start_run_event()` for `dl_server_stop`, so that transition model is worth checking when debugging.

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss.h`
Purpose/integration: generated automaton definition for `nomiss`; provides state/event/env enums and the transition matrix consumed by the HA monitor runtime.  
Symbols/config/deps: states are `ready`, `idle`, `running`, `sleeping`, `throttled`; events cover replenishment, server idle/stop, throttle, switch-in, suspend, and wakeup; envs are `clk`, `is_constr_dl`, `is_defer`. `env_max_stored_nomiss = is_constr_dl_nomiss` plus `HA_CLK_NS` indicates stored env slots and nanosecond timer use.  
Risks/study notes: `INVALID_STATE` entries are violation edges; only `ready` is final/acceptable, so long-lived runtime states rely on the monitor engine rather than final-state acceptance; any spec changes require regenerating this file, not editing it manually.

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss_trace.h`
Purpose/integration: contributes `nomiss` trace event declarations to `rv_trace.h` when `CONFIG_RV_MON_NOMISS` is enabled.  
Symbols/config/deps: defines `event_nomiss`, `error_nomiss`, and `error_env_nomiss` using the `*_da_monitor_id` event classes, so traces include entity ID plus state/event/next-state or env.  
Risks/study notes: this is ABI-relevant tracepoint plumbing; event names become user-visible tracing interfaces.

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/Kconfig`
Purpose/integration: enables the `nrp` scheduler monitor, which checks that preemption requires `need_resched`.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y` except on `ARM64`; selects `DA_MON_EVENTS_ID` for per-task deterministic-automaton tracing with IDs.  
Risks/study notes: the help text explicitly calls it unstable on arm64, so architecture behavior is part of the monitor’s known risk profile.

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp.c`
Purpose/integration: per-task DA monitor for `need_resched`-driven preemption semantics; registers under `rv_sched`.  
Symbols/config/deps: handlers watch generic IRQ entry, optional x86 APIC vector tracepoints, `sched_set_need_resched_tp`, and `sched_entry_tp`; `handle_sched_need_resched()` always starts in `preempt_irq_nrp` for model simplification. Uses generated `nrp.h` and `rv/da_monitor.h`.  
Risks/study notes: x86 gets richer vector coverage than other architectures; the comment admits the model intentionally simplifies actual state by collapsing resched/preempt IRQ starts, so mismatches near nested IRQ paths are the place to study first.

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp.h`
Purpose/integration: generated DA automaton for `nrp`.  
Symbols/config/deps: states are `preempt_irq`, `any_thread_running`, `nested_preempt`, `rescheduling`; events are `irq_entry`, `sched_need_resched`, `schedule_entry`, `schedule_entry_preempt`; only `any_thread_running` is final.  
Risks/study notes: `INVALID_STATE` on `schedule_entry_preempt` from `any_thread_running` encodes the core violation: preemptive scheduling without prior resched signaling.

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp_trace.h`
Purpose/integration: adds `nrp` DA tracepoints to `rv_trace.h`.  
Symbols/config/deps: defines `event_nrp` and `error_nrp` via ID-carrying DA event classes under `CONFIG_RV_MON_NRP`.  
Risks/study notes: tracepoint naming is stable user/kernel interface surface for RV diagnostics.

## `sources/bpf-next/kernel/trace/rv/monitors/opid/Kconfig`
Purpose/integration: enables `opid`, a scheduler monitor checking that selected operations happen with interrupts and preemption disabled.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `HA_MON_EVENTS_IMPLICIT`, meaning hybrid-automaton tracing without an explicit object ID.  
Risks/study notes: its semantics are tied to tracepoint execution context rather than task IDs, so it is intentionally per-CPU/global-context flavored.

## `sources/bpf-next/kernel/trace/rv/monitors/opid/opid.c`
Purpose/integration: per-CPU HA monitor validating that `sched_set_need_resched` and `sched_waking` occur with appropriate IRQ/preemption state. Registers under `rv_sched`.  
Symbols/config/deps: `ha_get_env()` samples `irqs_disabled()` and `preempt_count()`; `ha_verify_guards()` enforces IRQ-off for resched and IRQ+preempt-off for waking; handlers emit `sched_need_resched_opid` and `sched_waking_opid`. Uses generated `opid.h` and `rv/ha_monitor.h`.  
Risks/study notes: the preemption check deliberately treats `preempt_count == 1` as effectively enabled because the tracepoint wrapper increments it under `CONFIG_PREEMPTION`; that subtle adjustment is central to interpreting violations.

## `sources/bpf-next/kernel/trace/rv/monitors/opid/opid.h`
Purpose/integration: generated HA automaton for `opid`.  
Symbols/config/deps: single state `any`; events `sched_need_resched` and `sched_waking`; envs `irq_off` and `preempt_off`; transition table self-loops on all events, so behavior is enforced entirely by guard checks, not state progression.  
Risks/study notes: because there is only one final state, all violations come from env guard failure, which simplifies trace interpretation.

## `sources/bpf-next/kernel/trace/rv/monitors/opid/opid_trace.h`
Purpose/integration: declares trace events for `opid` in `rv_trace.h`.  
Symbols/config/deps: defines `event_opid`, `error_opid`, and `error_env_opid` using implicit HA/DA event classes under `CONFIG_RV_MON_OPID`.  
Risks/study notes: no object ID is logged, consistent with per-CPU implicit monitoring.

## `sources/bpf-next/kernel/trace/rv/monitors/pagefault/Kconfig`
Purpose/integration: enables the `pagefault` monitor in the RT application monitor group.  
Symbols/config/deps: depends on `RV`, `RV_MON_RTAPP`, `X86 || RISCV`, and `MMU`; selects `RV_LTL_MONITOR` and `LTL_MON_EVENTS_ID`; defaults `y`.  
Risks/study notes: architecture gating reflects dependence on available page-fault tracepoints/exceptions plumbing; it is designed to be production-safe when disabled.

## `sources/bpf-next/kernel/trace/rv/monitors/pagefault/pagefault.c`
Purpose/integration: per-task LTL monitor ensuring RT or DL tasks do not incur page faults; registers beneath `rv_rtapp`.  
Symbols/config/deps: `ltl_atoms_fetch()` sets `LTL_RT` via `rt_or_dl_task(task)`; `ltl_atoms_init()` clears `LTL_PAGEFAULT` on task creation; page-fault handlers pulse `LTL_PAGEFAULT` on current task for both user and kernel faults. Uses generated `pagefault.h` and `rv/ltl_monitor.h`.  
Risks/study notes: PI-boosted tasks are intentionally treated as RT-relevant, expanding coverage beyond nominal RT classes; the property is purely observational and does not distinguish benign vs problematic fault causes.

## `sources/bpf-next/kernel/trace/rv/monitors/pagefault/pagefault.h`
Purpose/integration: generated Buchi automaton for the page-fault LTL property.  
Symbols/config/deps: atoms are only `PAGEFAULT` and `RT`; single accepting state `S0`; acceptance condition is effectively `!rt || !pagefault` at each step.  
Risks/study notes: this is a very small invariant-style property; any violation is conceptually “RT task with pagefault atom high in same step.”

## `sources/bpf-next/kernel/trace/rv/monitors/pagefault/pagefault_trace.h`
Purpose/integration: contributes LTL trace events for `pagefault`.  
Symbols/config/deps: defines `event_pagefault` and `error_pagefault` using `event_ltl_monitor_id` / `error_ltl_monitor_id`, logging task identity plus Buchi state/atom sets.  
Risks/study notes: trace output is task-centric rather than monitor-instance ID-centric.

## `sources/bpf-next/kernel/trace/rv/monitors/rtapp/Kconfig`
Purpose/integration: defines the `rtapp` monitor container for real-time application checks.  
Symbols/config/deps: depends on `RV` and `RV_PER_TASK_MONITORS >= 2`; no default, no event-class selection, because it is a grouping container rather than a concrete monitor.  
Risks/study notes: task monitor slot pressure matters here because child monitors are per-task.

## `sources/bpf-next/kernel/trace/rv/monitors/rtapp/rtapp.c`
Purpose/integration: registers `rv_rtapp` as a container monitor for RT application monitors like `sleep` and `pagefault`.  
Symbols/config/deps: `rv_rtapp` only provides name/description; `register_rtapp()` registers it with no parent, `unregister_rtapp()` removes it.  
Risks/study notes: no enable/disable/reset callbacks means container semantics come from `rv.c` list/parent handling.

## `sources/bpf-next/kernel/trace/rv/monitors/rtapp/rtapp.h`
Purpose/integration: forward declaration header for the `rv_rtapp` container.  
Symbols/config/deps: exports `extern struct rv_monitor rv_rtapp;` for child monitors.  
Risks/study notes: trivial but central for nesting child monitor registration without circular definitions.

## `sources/bpf-next/kernel/trace/rv/monitors/sched/Kconfig`
Purpose/integration: defines the `sched` container monitor for scheduler-specification monitors.  
Symbols/config/deps: depends on `RV` and `RV_PER_TASK_MONITORS >= 3`; no defaults or selected event classes.  
Risks/study notes: slot requirement is higher than `rtapp`, reflecting multiple per-task scheduler monitors.

## `sources/bpf-next/kernel/trace/rv/monitors/sched/sched.c`
Purpose/integration: registers `rv_sched` as the container for scheduler-related monitors such as `nrp`, `sco`, `scpd`, `snep`, `snroc`, `sssw`, and `sts`.  
Symbols/config/deps: `rv_sched` has descriptive metadata but null control callbacks.  
Risks/study notes: container enable/disable behavior is provided externally by `rv.c` by walking child monitors.

## `sources/bpf-next/kernel/trace/rv/monitors/sched/sched.h`
Purpose/integration: forward declaration for the scheduler monitor container.  
Symbols/config/deps: exports `extern struct rv_monitor rv_sched;`.  
Risks/study notes: header is minimal but required by every scheduler child monitor.

## `sources/bpf-next/kernel/trace/rv/monitors/sco/Kconfig`
Purpose/integration: enables `sco`, checking that `sched_set_state` happens only in thread context.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: implicit-event tracing means no task ID is reported; the property is per-CPU/context-oriented.

## `sources/bpf-next/kernel/trace/rv/monitors/sco/sco.c`
Purpose/integration: per-CPU DA monitor for scheduling-context operations; child of `rv_sched`.  
Symbols/config/deps: handlers map `sched_set_state_tp`, `sched_entry_tp`, and `sched_exit_tp` to `sched_set_state_sco`, `schedule_entry_sco`, and `schedule_exit_sco`. Uses generated `sco.h` and DA monitor runtime.  
Risks/study notes: the model only distinguishes thread vs scheduling context, so problems usually mean tracepoint ordering/context surprises rather than deep state explosion.

## `sources/bpf-next/kernel/trace/rv/monitors/sco/sco.h`
Purpose/integration: generated DA automaton for `sco`.  
Symbols/config/deps: states are `thread_context` and `scheduling_context`; entering scheduler transitions to scheduling context, `sched_set_state` is invalid there, and `schedule_exit` is invalid from thread context.  
Risks/study notes: only `thread_context` is final, matching the intended quiescent state.

## `sources/bpf-next/kernel/trace/rv/monitors/sco/sco_trace.h`
Purpose/integration: declares trace events for `sco`.  
Symbols/config/deps: defines `event_sco` and `error_sco` via implicit DA event classes under `CONFIG_RV_MON_SCO`.  
Risks/study notes: event payload omits IDs by design.

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/Kconfig`
Purpose/integration: enables `scpd`, which checks that `schedule()` is called with preemption disabled.  
Symbols/config/deps: depends on `RV`, `TRACE_PREEMPT_TOGGLE`, and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: availability depends on preempt toggle tracepoints, so build/runtime coverage changes with kernel config.

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd.c`
Purpose/integration: per-CPU DA monitor for schedule/preemption-disable ordering; child of `rv_sched`.  
Symbols/config/deps: listens to `preempt_disable`, `preempt_enable`, `sched_entry_tp`, and `sched_exit_tp`; translates them into generated `scpd` events.  
Risks/study notes: schedule entry/exit are accepted only while the automaton believes scheduling is allowed, so false positives would likely come from missing/disabled preempt tracepoints.

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd.h`
Purpose/integration: generated DA automaton for `scpd`.  
Symbols/config/deps: states `cant_sched` and `can_sched`; `preempt_disable` moves into `can_sched`, `preempt_enable` returns to `cant_sched`, and schedule entry/exit are only legal in `can_sched`.  
Risks/study notes: initial state is `cant_sched`, so monitors only permit scheduling after an observed disable transition.

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd_trace.h`
Purpose/integration: tracepoint declarations for `scpd`.  
Symbols/config/deps: defines `event_scpd` and `error_scpd` using implicit DA event classes.  
Risks/study notes: user-visible tracing ABI is minimal: state/event/next-state only.

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/Kconfig`
Purpose/integration: enables the `sleep` monitor under `rtapp`, checking RT tasks do not sleep in latency-harmful ways.  
Symbols/config/deps: depends on `RV`, `HAVE_SYSCALL_TRACEPOINTS`, `RV_MON_RTAPP`; selects `RV_LTL_MONITOR`, `TRACE_IRQFLAGS`, and `LTL_MON_EVENTS_ID`; defaults `y`.  
Risks/study notes: `TRACE_IRQFLAGS` selection is explicitly called out as having performance cost, so this monitor is more intrusive than `pagefault`.

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep.c`
Purpose/integration: rich per-task LTL monitor for undesirable RT sleeps, waking provenance, and allowed exceptions; child of `rv_rtapp`.  
Symbols/config/deps: `ltl_atoms_fetch()` marks RT/PI-boosted tasks; `ltl_atoms_init()` initializes many policy atoms, with special handling for kernel threads, migration threads, and RCU threads. Trace handlers pulse/update atoms for `sched_set_state`, wake/waking provenance, RT-mutex contention, selected syscalls (`clock_nanosleep`, `futex`, `epoll_wait`), syscall exit cleanup, and `sched_kthread_stop`.  
Risks/study notes: logic spans syscall decoding, IRQ/NMI/task context sampling, and long-lived atom updates; the `FIXME` on `handle_kthread_stop()` acknowledges a race with other tracepoint handlers; this file is the best place to study monitor semantics because the generated Buchi automaton alone is hard to interpret.

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep.h`
Purpose/integration: generated Buchi automaton implementing the RT sleep property over a large atom set.  
Symbols/config/deps: defines 19 atoms covering sleep/wake causes, syscall classes, kernel-thread exemptions, and RT-mutex blocking; 8 Buchi states (`S0`-`S7`) encode allowed/violating progress. `ltl_start()` and `ltl_possible_next_states()` build transitions from derived boolean formulas (`val*`).  
Risks/study notes: this is intentionally machine-generated and dense; study it by grouping atoms into policy families rather than following raw `valNN` temporaries. Acceptance semantics depend on the LTL engine, so state names are opaque.

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep_trace.h`
Purpose/integration: LTL trace event declarations for the `sleep` monitor.  
Symbols/config/deps: defines `event_sleep` and `error_sleep`, logging task, current Buchi state set, atom set, and next-state set.  
Risks/study notes: high atom count makes trace output potentially noisy; tooling likely needs atom-name decoding from `sleep.h`.

## `sources/bpf-next/kernel/trace/rv/monitors/snep/Kconfig`
Purpose/integration: enables `snep`, checking that `schedule()` does not enable preemption.  
Symbols/config/deps: depends on `RV`, `TRACE_PREEMPT_TOGGLE`, and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: sibling to `scpd`, but checking the inverse relationship around scheduling context.

## `sources/bpf-next/kernel/trace/rv/monitors/snep/snep.c`
Purpose/integration: per-CPU DA monitor for “schedule does not enable preempt”; child of `rv_sched`.  
Symbols/config/deps: handlers observe preempt disable/enable plus scheduler enter/exit and map them to generated `snep` events.  
Risks/study notes: because both preempt transitions use `da_handle_start_event()`, the model tolerates monitor start from observed control-flow edges rather than requiring prior history.

## `sources/bpf-next/kernel/trace/rv/monitors/snep/snep.h`
Purpose/integration: generated DA automaton for `snep`.  
Symbols/config/deps: states are `non_scheduling_context` and `scheduling_contex`; entering scheduler moves to scheduling context, where both preempt enable and disable are invalid until `schedule_exit`.  
Risks/study notes: state name has a typo (`contex`) in generated strings/enums; that is harmless internally but user-visible in trace output.

## `sources/bpf-next/kernel/trace/rv/monitors/snep/snep_trace.h`
Purpose/integration: tracepoint declarations for `snep`.  
Symbols/config/deps: defines `event_snep` and `error_snep` under `CONFIG_RV_MON_SNEP`.  
Risks/study notes: same implicit DA payload shape as other per-CPU scheduler monitors.

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/Kconfig`
Purpose/integration: enables `snroc`, checking that `sched_set_state` happens only in the target task’s own context.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_ID` for per-task event IDs.  
Risks/study notes: task-context ownership is the core invariant; violations likely surface scheduler misuse or tracepoint misuse.

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc.c`
Purpose/integration: per-task DA monitor for “set non runnable on own context”; child of `rv_sched`.  
Symbols/config/deps: `handle_sched_set_state()` emits event on the target task; `handle_sched_switch()` starts `prev` with switch-out and advances `next` with switch-in. Uses generated `snroc.h`.  
Risks/study notes: this monitor’s correctness depends on task association, not CPU context; races around context switches are delegated to the DA runtime retry logic.

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc.h`
Purpose/integration: generated DA automaton for `snroc`.  
Symbols/config/deps: states `other_context` and `own_context`; `sched_switch_in` enters own context, `sched_switch_out` leaves it, and `sched_set_state` is only legal while in own context.  
Risks/study notes: initial state is `other_context`, so newly observed tasks are assumed not current until switched in.

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc_trace.h`
Purpose/integration: tracepoint declarations for `snroc`.  
Symbols/config/deps: defines ID-carrying `event_snroc` and `error_snroc` events.  
Risks/study notes: the ID is the DA monitor’s task identifier, typically pid.

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/Kconfig`
Purpose/integration: enables `sssw`, checking that sleepable state changes lead to sleeping and that sleeping tasks require wakeup.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_ID`.  
Risks/study notes: this property is broader than plain sleep/wake ordering because it also models yields, preemption, signal wakeups, and RT lock waits.

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw.c`
Purpose/integration: per-task DA monitor for set-state/sleep/switch/wakeup interactions; child of `rv_sched`.  
Symbols/config/deps: `handle_sched_set_state()` distinguishes runnable vs sleepable, `handle_sched_switch()` separates preempt/yield/blocking/suspend cases based on `preempt` and `prev_state`, `handle_sched_wakeup()` starts from wakeup, and `handle_signal_deliver()` models signal-driven runnable transitions.  
Risks/study notes: `TASK_RTLOCK_WAIT` gets special treatment as a racy blocking case; this is a useful clue for interpreting odd scheduler trace sequences.

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw.h`
Purpose/integration: generated DA automaton for `sssw`.  
Symbols/config/deps: states are `runnable`, `signal_wakeup`, `sleepable`, `sleeping`; events cover state changes, switch variants, wakeup, and signal delivery; only `runnable` is final.  
Risks/study notes: many `INVALID_STATE` edges enforce that once genuinely sleeping, almost every event except wakeup is illegal.

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw_trace.h`
Purpose/integration: tracepoint declarations for `sssw`.  
Symbols/config/deps: defines ID-based `event_sssw` and `error_sssw`.  
Risks/study notes: trace IDs are important because semantics are per-task, not per-CPU.

## `sources/bpf-next/kernel/trace/rv/monitors/stall/Kconfig`
Purpose/integration: enables `stall`, a sample HA monitor for tasks stalled longer than a threshold.  
Symbols/config/deps: depends only on `RV`; selects `HA_MON_EVENTS_ID`; no parent container.  
Risks/study notes: help text explicitly presents it as an illustrative sample, so its model is pedagogical as much as production-oriented.

## `sources/bpf-next/kernel/trace/rv/monitors/stall/stall.c`
Purpose/integration: per-task HA monitor timing how long a task stays enqueued without running; standalone RV monitor.  
Symbols/config/deps: module param `threshold_jiffies`; env `clk_stall` uses jiffy-based timers; guards reset timer on wakeup or preemption; trace handlers observe `sched_switch` and `sched_wakeup`. Uses generated `stall.h` and `rv/ha_monitor.h`.  
Risks/study notes: threshold granularity is jiffies, not ns; monitor treats wakeup of already-enqueued tasks as timer reset, so it measures starvation-like delay rather than total runnable lifetime.

## `sources/bpf-next/kernel/trace/rv/monitors/stall/stall.h`
Purpose/integration: generated HA automaton for `stall`.  
Symbols/config/deps: states `dequeued`, `enqueued`, `running`; events are `sched_switch_in`, `sched_switch_preempt`, `sched_switch_wait`, `sched_wakeup`; env is just `clk`.  
Risks/study notes: `env_max_stored_stall = env_max_stall` is slightly unusual naming but valid; only `dequeued` is final, so persistent runnable/running states are operational, not acceptance-oriented.

## `sources/bpf-next/kernel/trace/rv/monitors/stall/stall_trace.h`
Purpose/integration: tracepoint declarations for the `stall` HA monitor.  
Symbols/config/deps: defines `event_stall`, `error_stall`, and `error_env_stall` with monitor-instance IDs.  
Risks/study notes: env errors are relevant here because violations can be timing-based rather than transition-based.

## `sources/bpf-next/kernel/trace/rv/monitors/sts/Kconfig`
Purpose/integration: enables `sts`, checking scheduler/task-switch/IRQ relationships.  
Symbols/config/deps: depends on `RV`, `TRACE_IRQFLAGS`, and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: it relies on IRQ flag tracepoints and is one of the richer scheduler-context models.

## `sources/bpf-next/kernel/trace/rv/monitors/sts/sts.c`
Purpose/integration: per-CPU DA monitor for “schedule implies task switch” and related IRQ/disable sequencing; child of `rv_sched`.  
Symbols/config/deps: handlers watch IRQ enable/disable, generic IRQ entry, optional x86 APIC vector IRQs, `sched_switch`, and schedule entry/exit. Uses generated `sts.h`.  
Risks/study notes: architecture coverage differs as in `nrp`; the model assumes scheduler activity and switches stay tightly coupled, so spurious or missing tracepoints around IRQ boundaries would be the first debugging target.

## `sources/bpf-next/kernel/trace/rv/monitors/sts/sts.h`
Purpose/integration: generated DA automaton for `sts`.  
Symbols/config/deps: states include `can_sched`, `cant_sched`, `disable_to_switch`, `enable_to_exit`, `in_irq`, `scheduling`, `switching`; events are IRQ disable/enable/entry, `sched_switch`, and schedule entry/exit.  
Risks/study notes: the transition table encodes a fairly strict protocol: scheduling starts from `can_sched`, must disable IRQs before switching, and must return through `schedule_exit` from `enable_to_exit`.

## `sources/bpf-next/kernel/trace/rv/monitors/sts/sts_trace.h`
Purpose/integration: tracepoint declarations for `sts`.  
Symbols/config/deps: defines `event_sts` and `error_sts` under `CONFIG_RV_MON_STS`.  
Risks/study notes: no IDs are logged, matching per-CPU semantics.

## `sources/bpf-next/kernel/trace/rv/monitors/wip/Kconfig`
Purpose/integration: enables `wip`, a sample per-CPU monitor illustrating wakeup-in-preemptive behavior and tracepoint limitations.  
Symbols/config/deps: depends on `RV` and `TRACE_PREEMPT_TOGGLE`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: help text frames it as an example monitor, not a robust correctness spec.

## `sources/bpf-next/kernel/trace/rv/monitors/wip/wip.c`
Purpose/integration: per-CPU sample DA monitor for wakeups while non-preemptive; standalone monitor.  
Symbols/config/deps: hooks `preempt_enable`, `preempt_disable`, and `sched_waking`; events are generated from `wip.h` via DA helpers.  
Risks/study notes: ordering of detach differs from attach but is benign; semantics intentionally demonstrate limitations of preempt trace events.

## `sources/bpf-next/kernel/trace/rv/monitors/wip/wip.h`
Purpose/integration: generated DA automaton for `wip`.  
Symbols/config/deps: states `preemptive` and `non_preemptive`; only `sched_waking` in `non_preemptive` is legal, and waking in `preemptive` is an invalid transition by construction.  
Risks/study notes: as sample code, the property is intentionally simple and illustrative.

## `sources/bpf-next/kernel/trace/rv/monitors/wip/wip_trace.h`
Purpose/integration: tracepoint declarations for `wip`.  
Symbols/config/deps: defines `event_wip` and `error_wip` under implicit DA event classes.  
Risks/study notes: useful primarily for monitor-development and demo tracing.

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/Kconfig`
Purpose/integration: enables `wwnr`, a sample per-task “wakeup while not running” monitor.  
Symbols/config/deps: depends on `RV`; selects `DA_MON_EVENTS_ID`.  
Risks/study notes: help text says the model is intentionally broken to test reactors, so violations are expected and pedagogical.

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr.c`
Purpose/integration: sample per-task DA monitor driven by `sched_switch` and `sched_wakeup`; standalone.  
Symbols/config/deps: `handle_switch()` starts monitoring only after a first interruptible suspension, then emits switch-out/switch-in; `handle_wakeup()` emits wakeup on target task.  
Risks/study notes: because the model is intentionally flawed, this file is more useful for learning DA monitor integration than for scheduler correctness.

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr.h`
Purpose/integration: generated DA automaton for `wwnr`.  
Symbols/config/deps: states are `not_running` and `running`; `wakeup` is only legal in `not_running`, and `switch_in` only from `not_running`.  
Risks/study notes: the deliberate “broken” behavior is visible in the transition table and should trigger reactors for testing.

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr_trace.h`
Purpose/integration: tracepoint declarations for `wwnr`.  
Symbols/config/deps: defines ID-based `event_wwnr` and `error_wwnr`; comment notes the ID is the task pid.  
Risks/study notes: this is part of the monitor’s didactic value, since reactor tests can key on task IDs.

## `sources/bpf-next/kernel/trace/rv/reactor_panic.c`
Purpose/integration: registers a reactor named `panic` that panics the kernel on RV exceptions.  
Symbols/config/deps: `rv_panic_reaction()` forwards to `vpanic()`, and `rv_panic` is registered/unregistered at module init/exit.  
Risks/study notes: this is intentionally destructive; useful for fail-stop deployments but dangerous in exploratory testing.

## `sources/bpf-next/kernel/trace/rv/reactor_printk.c`
Purpose/integration: registers a `printk` reactor that logs RV exceptions without stopping the system.  
Symbols/config/deps: `rv_printk_reaction()` calls `vprintk_deferred()`; module just registers/unregisters the reactor.  
Risks/study notes: deferred printk avoids some recursion/latency concerns versus direct printk, but high-frequency violations can still flood logs.

## `sources/bpf-next/kernel/trace/rv/rv.c`
Purpose/integration: core RV monitor registry and tracefs control plane. It owns monitor lists, nesting/container semantics, enable/disable/reset paths, task-monitor slot accounting, and the `rv/` tracefs interface (`available_monitors`, `enabled_monitors`, `monitoring_on`, per-monitor dirs).  
Symbols/config/deps: central routines include `rv_get_task_monitor_slot()`, `rv_is_nested_monitor()`, `rv_is_container_monitor()`, `rv_enable_monitor()`, `rv_disable_monitor()`, `rv_register_monitor()`, `rv_unregister_monitor()`, `rv_init_interface()`, and helpers for seq_file/file operations. It depends on `tracefs`, tracepoint synchronization, reactors population, and guard macros.  
Risks/study notes: correctness hinges on `rv_interface_lock` plus `tracepoint_synchronize_unregister()` after disable/toggle operations; container enable/disable iterates children by list order, so registration ordering is semantically important; `monitoring_on` stops event processing without detaching probes, requiring reset-before-reenable to resync state.

## `sources/bpf-next/kernel/trace/rv/rv.h`
Purpose/integration: private RV core header shared by `rv.c` and reactor code.  
Symbols/config/deps: defines `struct rv_interface`, tracefs helper macros, `MAX_RV_MONITOR_NAME_SIZE`, `MAX_RV_REACTOR_NAME_SIZE`, `DEFINE_FREE(rv_remove, ...)`, and declarations for monitor/container/reactor helpers.  
Risks/study notes: conditional inline stubs for reactor support keep call sites simple when `CONFIG_RV_REACTORS` is off.

## `sources/bpf-next/kernel/trace/rv/rv_reactors.c`
Purpose/integration: reactor registry and tracefs UI for selecting per-monitor reactions and globally toggling reactions.  
Symbols/config/deps: manages `rv_reactors_list`, `available_reactors`, per-monitor `reactors` file, `reacting_on`, built-in `nop` reactor, and exported APIs `rv_register_reactor()`, `rv_unregister_reactor()`, `reactor_populate_monitor()`, `rv_react()`. `monitor_swap_reactors()` temporarily disables enabled monitors while replacing reactors.  
Risks/study notes: container reactor changes apply to children and may re-enable children that were previously off; memory-ordering via `smp_rmb()/smp_wmb()` protects concurrent readers of `reacting_on`; `rv_react()` uses a custom lockdep map to annotate reaction context.

## `sources/bpf-next/kernel/trace/rv/rv_trace.h`
Purpose/integration: master tracepoint definition header for RV monitor event streams.  
Symbols/config/deps: declares event classes for implicit and ID-based DA events, HA env errors, and LTL events, then includes per-monitor `*_trace.h` snippets under config guards. It also defines maintenance event `rv_retries_error` and emits trace definitions via `define_trace.h`.  
Risks/study notes: this file is ABI-critical for user-space tracing; adding a new monitor requires wiring its trace snippet into the right config block here, not just creating the monitor-local header.

## `sources/bpf-next/kernel/trace/simple_ring_buffer.c`
Purpose/integration: implements a lightweight per-CPU ring buffer with a swappable reader page, page-linked head/tail tracking, reserve/commit APIs, reset/load/unload flows, and metadata accounting.  
Symbols/config/deps: major routines are `simple_ring_buffer_swap_reader_page()`, `simple_ring_buffer_reserve()`, `simple_ring_buffer_commit()`, `simple_ring_buffer_reset()`, `simple_ring_buffer_init_mm()`, `simple_ring_buffer_unload_mm()`, and `simple_ring_buffer_enable_tracing()`. Internally it uses link-tag bits (`SIMPLE_RB_LINK_HEAD`, `SIMPLE_RB_LINK_HEAD_MOVING`), page helpers, atomic status transitions (`READY/WRITING/UNAVAILABLE`), and timestamp extension records compatible with ring-buffer event layout.  
Risks/study notes: this code is concurrency-sensitive: head discovery relies on release/acquire ordering, writer/reader race handling uses tagged list pointers and cmpxchg loops, and teardown waits for outstanding writers by status transition; `init_mm()` appears to set `meta->nr_subbufs` before `nr_pages` is finalized, worth rechecking against struct expectations.

## `sources/bpf-next/kernel/trace/synth_event_gen_test.c`
Purpose/integration: self-test module demonstrating in-kernel synthetic event creation and emission APIs. It creates three synthetic events through different APIs, emits sample instances, then disables and deletes them on unload.  
Symbols/config/deps: exercises `synth_event_gen_cmd_start()/add_field()/end()`, `synth_event_create()`, `trace_get_event_file()`, `trace_array_set_clr_event()`, `synth_event_trace_array()`, `synth_event_trace_start()/add_next_val()/add_val()/trace_end()`, and `synth_event_delete()`. Static globals hold `trace_event_file *` handles for cleanup.  
Risks/study notes: cleanup paths are carefully staged because enabled synthetic events cannot be removed; many test values are string pointers cast to `u64`, so this is API-usage code, not a type-safety example; if init fails mid-sequence, rollback logic disables and deletes already-created events.
