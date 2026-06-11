## `sources/systemtap/runtime/linux/autoconf-get_user_pages-flags.c`
Purpose: compile-time probe for the `get_user_pages()` signature variant that uses `unsigned int gup_flags` instead of `write/force`. Key symbols/deps: `gupr_wrapper()`, `<linux/mm.h>`, direct call to `get_user_pages(tsk, mm, start, nr_pages, gup_flags, pages, vmas)`. Integration/risk/study: used to select the correct SystemTap compatibility path for 4.4-era kernels; it only proves header-level callability, not export/runtime availability.

## `sources/systemtap/runtime/linux/autoconf-get_user_pages-notask_struct.c`
Purpose: detects the Linux 5.9-era `get_user_pages()` form with no `task_struct *` parameter. Key symbols/deps: `gupr_wrapper(struct mm_struct *mm, ...)` in `<linux/mm.h>`. Integration/risk/study: drives conditional code for post-5.9 GUP APIs; study together with the earlier `...-flags.c` probe because both dimensions matter.

## `sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-flags.c`
Purpose: checks whether `get_user_pages_remote()` switched from `write/force` to `gup_flags`. Key symbols/deps: `gupr_wrapper(...)`, `<linux/mm.h>`, remote-GUP call path. Integration/risk/study: build-time API discriminator for remote page pinning support; only signature shape is tested.

## `sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-flags_locked.c`
Purpose: detects the added trailing `int *locked` parameter on `get_user_pages_remote()`. Key symbols/deps: `gupr_wrapper2(...)`, `<linux/mm.h>`, call with `..., vmas, locked`. Integration/risk/study: compatibility hinge for kernels after the `locked` change; note the distinct wrapper name to avoid collision with the non-locked probe.

## `sources/systemtap/runtime/linux/autoconf-get_user_pages_remote-notask_struct.c`
Purpose: detects the Linux 5.9+ `get_user_pages_remote()` form with no `task_struct *`. Key symbols/deps: wrapper takes only `struct mm_struct *mm` plus `locked`. Integration/risk/study: combines with the prior remote-GUP probes to choose among several remote pinning call patterns.

## `sources/systemtap/runtime/linux/autoconf-grsecurity.c`
Purpose: checks for PaX/grsecurity-altered `struct module` layout exposing split RX/RW size fields. Key symbols/deps: `t->init_size_rw`, `init_size_rx`, `core_size_rw`, `core_size_rx` from `<linux/module.h>`. Integration/risk/study: affects module memory accounting/printing paths; risk is distro patch divergence rather than upstream kernel versioning.

## `sources/systemtap/runtime/linux/autoconf-hlist-4args.c`
Purpose: detects the 4-argument `hlist_for_each_entry()` macro form. Key symbols/deps: `<linux/list.h>`, `struct foo`, `hlist_for_each_entry(fooptr, n, h, foo_a)`. Integration/risk/study: used to adapt list iteration wrappers/macros; macro shape matters more than symbol export.

## `sources/systemtap/runtime/linux/autoconf-hlist_add_tail_rcu.c`
Purpose: checks whether `hlist_add_tail_rcu()` exists. Key symbols/deps: `<linux/rculist.h>`, `foo(struct hlist_node *, struct hlist_head *)`. Integration/risk/study: gates RCU list insertion helpers in compatibility code; pure presence probe.

## `sources/systemtap/runtime/linux/autoconf-hrtimer-getset-expires.c`
Purpose: verifies availability of `hrtimer_get_expires()` and `hrtimer_set_expires()`. Key symbols/deps: `<linux/hrtimer.h>`, single helper `____autoconf_func`. Integration/risk/study: relevant for timer manipulation code that wants accessor APIs instead of struct-field access.

## `sources/systemtap/runtime/linux/autoconf-hrtimer-rel.c`
Purpose: checks whether `HRTIMER_REL` exists as a constant distinct from `HRTIMER_MODE_REL`. Key symbols/deps: global `int x = HRTIMER_REL;`. Integration/risk/study: tiny compile probe for enum/define compatibility.

## `sources/systemtap/runtime/linux/autoconf-hrtimer_init.c`
Purpose: validates the `hrtimer_init()` call form using `CLOCK_MONOTONIC` and `HRTIMER_MODE_REL`. Key symbols/deps: stack `struct hrtimer timer`, `<linux/hrtimer.h>`. Integration/risk/study: ensures timer setup code can use current init API.

## `sources/systemtap/runtime/linux/autoconf-hw_breakpoint_context.c`
Purpose: detects `register_wide_hw_breakpoint()` with added `void *context`. Key symbols/deps: `<linux/hw_breakpoint.h>`, wrapper `hw_breakpoint_context(...)`. Integration/risk/study: selects the perf/hw-breakpoint callback registration variant used by runtime probes.

## `sources/systemtap/runtime/linux/autoconf-inode-private.c`
Purpose: checks for `struct inode.i_private` replacing older `u.generic_ip`. Key symbols/deps: designated initializer `.i_private=(void *)0` from `<linux/fs.h>`. Integration/risk/study: a field-layout probe for filesystem-related runtime code.

## `sources/systemtap/runtime/linux/autoconf-inode-rwsem.c`
Purpose: detects `struct inode.i_rwsem` replacing older `i_mutex`. Key symbols/deps: designated initializer with `__RWSEM_INITIALIZER(i.i_rwsem)`. Integration/risk/study: important for locking compatibility around inode operations.

## `sources/systemtap/runtime/linux/autoconf-inode-uretprobes.c`
Purpose: checks whether uretprobes are supported in the inode/uprobes API. Key symbols/deps: guarded by `CONFIG_ARCH_SUPPORTS_UPROBES` and `CONFIG_UPROBES`; `struct uprobe_consumer uc = { .ret_handler = NULL }`. Integration/risk/study: compile failure deliberately signals unavailable uretprobe support.

## `sources/systemtap/runtime/linux/autoconf-kallsyms_6_3.c`
Purpose: detects the `module_kallsyms_on_each_symbol(const char *modname, fn, data)` prototype. Key symbols/deps: forward declaration against `<linux/module.h>`. Integration/risk/study: used by kprobe symbol-resolution compatibility logic; signature drift matters.

## `sources/systemtap/runtime/linux/autoconf-kallsyms_6_4.c`
Purpose: detects the `kallsyms_on_each_symbol(fn, data)` form without module argument. Key symbols/deps: `<linux/kallsyms.h>`. Integration/risk/study: pairs with `..._6_3.c` to choose correct callback wrappers in `kprobes.c`.

## `sources/systemtap/runtime/linux/autoconf-kernel_read-new-args.c`
Purpose: checks for the newer `kernel_read(struct file *, void *, size_t, loff_t *)` API. Key symbols/deps: wrapper `foo(...)`, `<linux/fs.h>`. Integration/risk/study: build-time selector for runtime file-reading helpers; comment records the old `int/char*/offset-first` form.

## `sources/systemtap/runtime/linux/autoconf-kprobe-symbol-name.c`
Purpose: verifies `struct kprobe` has a writable `symbol_name` member. Key symbols/deps: `<linux/kprobes.h>`, `kp->symbol_name = "dummy";`. Integration/risk/study: needed for symbol-based kprobe registration in `kprobes.c`.

## `sources/systemtap/runtime/linux/autoconf-ktime-get-real.c`
Purpose: detects `ktime_get_real_ts(struct timespec *)`. Key symbols/deps: `<linux/ktime.h>`, helper calling `ktime_get_real_ts(ts)`. Integration/risk/study: a timekeeping API probe for wall-clock retrieval.

## `sources/systemtap/runtime/linux/autoconf-linux-sched_headers.c`
Purpose: checks for the post-split scheduler header layout. Key symbols/deps: includes `<uapi/linux/sched/types.h>`, `<linux/sched/clock.h>`, `loadavg.h`, `mm.h`, `task_stack.h`. Integration/risk/study: indicates include hygiene required by newer kernels; no executable logic.

## `sources/systemtap/runtime/linux/autoconf-linux-unaligned-h.c`
Purpose: verifies `<linux/unaligned.h>` exists. Key symbols/deps: include-only probe. Integration/risk/study: drives compatibility around unaligned access helpers.

## `sources/systemtap/runtime/linux/autoconf-local-clock.c`
Purpose: checks availability/declaration of `local_clock()`, including cases where `<linux/sched.h>` no longer brings it in transitively. Key symbols/deps: includes `<linux/blkdev.h>` as a header-workaround, then calls `local_clock()`. Integration/risk/study: indicates include-path and inline/export changes around sched clock code.

## `sources/systemtap/runtime/linux/autoconf-lockdown-debugfs.c`
Purpose: detects `security_locked_down(LOCKDOWN_DEBUGFS)`. Key symbols/deps: `<linux/security.h>`, `LOCKDOWN_DEBUGFS`. Integration/risk/study: used to adapt behavior on kernels with lockdown-enforced debugfs restrictions.

## `sources/systemtap/runtime/linux/autoconf-lockdown-kernel.c`
Purpose: checks for `kernel_is_locked_down(const char *)`. Key symbols/deps: `<linux/kernel.h>`, trivial `foo()` call. Integration/risk/study: indicates older/newer lockdown API split.

## `sources/systemtap/runtime/linux/autoconf-mm-context-vdso-base.c`
Purpose: probes for `tsk->mm->context.vdso_base`. Key symbols/deps: `<linux/sched.h>`, direct field access. Integration/risk/study: used when runtime needs VDSO address discovery; field names vary across architectures/kernels.

## `sources/systemtap/runtime/linux/autoconf-mm-context-vdso.c`
Purpose: probes for `tsk->mm->context.vdso` pointer form. Key symbols/deps: `<linux/sched.h>`. Integration/risk/study: complementary to `...vdso-base.c`; only one field shape may exist.

## `sources/systemtap/runtime/linux/autoconf-mm-shmempages.c`
Purpose: checks for `MM_SHMEMPAGES`. Key symbols/deps: `<linux/sched.h>`, `(void) MM_SHMEMPAGES;`. Integration/risk/study: likely used for task/mm accounting compatibility.

## `sources/systemtap/runtime/linux/autoconf-mmap_lock.c`
Purpose: detects the `mmap_lock` API and helpers like `mmap_write_lock()` / `mmap_read_unlock()`. Key symbols/deps: `<linux/mm_types.h>`, `<linux/mmap_lock.h>`. Integration/risk/study: replaces older `mmap_sem` call sites in compatibility code.

## `sources/systemtap/runtime/linux/autoconf-mod_kallsyms.c`
Purpose: checks existence of `struct mod_kallsyms`. Key symbols/deps: `<linux/module.h>`, global `struct mod_kallsyms mk;`. Integration/risk/study: informs module symbol-table access strategies.

## `sources/systemtap/runtime/linux/autoconf-module-sect-attrs.c`
Purpose: verifies `struct module_sect_attrs` layout with `attrs[]` elements of type `struct module_sect_attr` containing `.address`. Key symbols/deps: `<linux/module.h>`, `moosas->attrs[0]`. Integration/risk/study: supports module section introspection in runtime tooling.

## `sources/systemtap/runtime/linux/autoconf-module_layout.c`
Purpose: checks for `struct module_layout`. Key symbols/deps: `<linux/module.h>`, global `ml`. Integration/risk/study: feeds print/memory-accounting compatibility.

## `sources/systemtap/runtime/linux/autoconf-module_memory.c`
Purpose: checks for `struct module_memory`. Key symbols/deps: `<linux/module.h>`, global `ml`. Integration/risk/study: alternative newer module memory layout probe.

## `sources/systemtap/runtime/linux/autoconf-nameidata.c`
Purpose: verifies `struct nameidata` still has `.path`. Key symbols/deps: `<linux/namei.h>`, designated initializer `.path={(void *)0}`. Integration/risk/study: path lookup internals are unstable; compile-only check avoids hard-coding by version.

## `sources/systemtap/runtime/linux/autoconf-netfilter-313b.c`
Purpose: checks one netfilter hook callback shape used by some 3.10/RHEL backports: `(ops, skb, nf_in, nf_out, state)`. Key symbols/deps: `<linux/netfilter.h>`, `struct nf_hook_ops netfilter_ops = { .hook = new_style_hook }`. Integration/risk/study: specifically handles vendor backport drift, not just upstream versions.

## `sources/systemtap/runtime/linux/autoconf-netfilter-4_1.c`
Purpose: detects the v4.1-era hook signature `(ops, skb, state)`. Key symbols/deps: `newer_style_hook`, `struct nf_hook_state`. Integration/risk/study: one step in the netfilter API migration chain.

## `sources/systemtap/runtime/linux/autoconf-netfilter-4_4.c`
Purpose: detects the v4.4-era hook signature `(void *priv, struct sk_buff *, const struct nf_hook_state *)` and loss of `owner`. Key symbols/deps: `even_newer_style_hook`, `struct nf_hook_ops`. Integration/risk/study: critical for modern hook registration code.

## `sources/systemtap/runtime/linux/autoconf-netfilter.c`
Purpose: checks the older “new style” netfilter hook signature `(const struct nf_hook_ops *, skb, in, out, okfn)`. Key symbols/deps: `<linux/netfilter.h>`, `netfilter_ops.hook`. Integration/risk/study: together with later probes, this lets runtime generate the right callback type.

## `sources/systemtap/runtime/linux/autoconf-nmi-uaccess-okay.c`
Purpose: detects non-inline `nmi_uaccess_okay()`. Key symbols/deps: `<linux/mm.h>`, `<asm/tlbflush.h>`, `bool foo(void)`. Integration/risk/study: used when probes need to guard user-memory access from NMI context.

## `sources/systemtap/runtime/linux/autoconf-nsset-complete.c`
Purpose: checks `struct nsset` contains `nsproxy`. Key symbols/deps: `<linux/nsproxy.h>`, zero-init `struct nsset set = {};`. Integration/risk/study: namespace plumbing probe for newer kernel namespace helpers.

## `sources/systemtap/runtime/linux/autoconf-old-inode-uprobes.c`
Purpose: detects the old inode-uprobes API using `register_uprobe` / `unregister_uprobe`. Key symbols/deps: guarded by uprobes config, stores function addresses in globals. Integration/risk/study: distinguishes pre-`uprobe_register` API kernels.

## `sources/systemtap/runtime/linux/autoconf-oneachcpu-retry.c`
Purpose: checks older `on_each_cpu()` form with a `retry` parameter. Key symbols/deps: includes arch/header workarounds, then calls `on_each_cpu(no_op, NULL, 0, 0)`. Integration/risk/study: reflects historic header hygiene problems and SMP API churn.

## `sources/systemtap/runtime/linux/autoconf-pagefault_disable.c`
Purpose: verifies `pagefault_disable()` / `pagefault_enable()` exist. Key symbols/deps: `<linux/uaccess.h>`. Integration/risk/study: foundational for nofault copy/deref code in runtime memory access paths.

## `sources/systemtap/runtime/linux/autoconf-pde_data.c`
Purpose: detects `pde_data(const struct inode *)`. Key symbols/deps: `<linux/proc_fs.h>`, commit note about moving proc entry data to `inode->i_private`. Integration/risk/study: used in procfs compatibility code.

## `sources/systemtap/runtime/linux/autoconf-perf-structpid.c`
Purpose: checks whether `perf_event_create_kernel_counter()` takes `struct task_struct *` rather than integer pid. Key symbols/deps: `<linux/perf_event.h>`, callback type `perf_overflow_handler_t`. Integration/risk/study: directly consumed by `perf.c` via `STAPCONF_PERF_STRUCTPID`.

## `sources/systemtap/runtime/linux/autoconf-pr32194-uprobe-register-unregister.c`
Purpose: verifies presence of `uprobe_unregister_nosync` and `uprobe_unregister_sync`. Key symbols/deps: `<linux/uprobes.h>`, globals `c` and `d` referencing function addresses. Integration/risk/study: selects unregister semantics for uprobe teardown.

## `sources/systemtap/runtime/linux/autoconf-pr33324-prev_padding.c`
Purpose: checks for `struct rchan_buf.prev_padding`. Key symbols/deps: `<linux/relay.h>`, designated initializer. Integration/risk/study: relay buffer layout probe.

## `sources/systemtap/runtime/linux/autoconf-pr33574-pno-type.c`
Purpose: checks for `struct proc_ns_operations.type`. Key symbols/deps: `<linux/proc_ns.h>`, designated initializer `.type = 0x0`. Integration/risk/study: namespace procfs ABI layout probe.

## `sources/systemtap/runtime/linux/autoconf-proc_ops.c`
Purpose: detects `struct proc_ops` and `.proc_open`, introduced when procfs stopped using `struct file_operations`. Key symbols/deps: `<linux/proc_fs.h>`, static `proc_ops_test`. Integration/risk/study: compile-time switch for procfs callback tables.

## `sources/systemtap/runtime/linux/autoconf-procfs-owner.c`
Purpose: checks whether `struct proc_dir_entry` still has `.owner`. Key symbols/deps: `<linux/proc_fs.h>`, stack `struct proc_dir_entry foo; foo.owner = ...`. Integration/risk/study: older procfs ownership field probe.

## `sources/systemtap/runtime/linux/autoconf-rcu_is_watching.c`
Purpose: detects `rcu_is_watching()` for suppressing RCU-unsafe probes in idle context. Key symbols/deps: `<linux/rcupdate.h>`, stub `_stp_runtime_get_context()`. Integration/risk/study: directly relevant to runtime safety in idle/NMI-like contexts.

## `sources/systemtap/runtime/linux/autoconf-real-parent.c`
Purpose: checks for `task_struct.real_parent`. Key symbols/deps: `<linux/sched.h>`, assigns `p = t.real_parent`. Integration/risk/study: task ancestry field names changed in some patched kernels.

## `sources/systemtap/runtime/linux/autoconf-regset.c`
Purpose: detects `task_user_regset_view(current)` and `struct user_regset` accessors. Key symbols/deps: `<linux/regset.h>`, calls `rs->get(...)`. Integration/risk/study: important for user-register access in `loc2c-runtime.h`.

## `sources/systemtap/runtime/linux/autoconf-relay-umode_t.c`
Purpose: checks whether relay/debugfs callback uses `umode_t` instead of `mode_t`. Key symbols/deps: `struct rchan_callbacks.create_buf_file`, `<linux/relay.h>`. Integration/risk/study: relay callback typedef drift probe.

## `sources/systemtap/runtime/linux/autoconf-relay_buf-per_cpu_ptr.c`
Purpose: detects relay channel buffer storage as a percpu pointer array. Key symbols/deps: `<linux/relay.h>`, `<linux/percpu.h>`, `BUILD_BUG_ON(sizeof(chan->buf) != sizeof(struct rchan_buf **))`, `per_cpu_ptr(chan->buf, cpu)`. Integration/risk/study: affects relay buffer lookup code; subtle because field type stays pointer-like.

## `sources/systemtap/runtime/linux/autoconf-ring_buffer-flags.c`
Purpose: checks `ring_buffer_lock_reserve()` signature including a flags argument. Key symbols/deps: `<linux/ring_buffer.h>`, call with three arguments after `NULL`. Integration/risk/study: ftrace ring-buffer API discriminator.

## `sources/systemtap/runtime/linux/autoconf-ring_buffer_lost_events.c`
Purpose: probes the `ring_buffer_peek()` form that accepts lost-event placeholders. Key symbols/deps: `<linux/ring_buffer.h>`, `ring_buffer_peek(NULL, 1, NULL, NULL)`. Integration/risk/study: ring buffer read-side ABI drift.

## `sources/systemtap/runtime/linux/autoconf-ring_buffer_read_prepare.c`
Purpose: checks existence of `ring_buffer_read_prepare()`. Key symbols/deps: `<linux/ring_buffer.h>`, `ring_buffer_read_prepare(NULL, 1)`. Integration/risk/study: used to distinguish kernels where prepare/start are split.

## `sources/systemtap/runtime/linux/autoconf-save-stack-trace-no-bp.c`
Purpose: detects a `dump_trace()` signature variant without one parameter present in other kernels. Key symbols/deps: `save_stack_trace_tsk()`, `dump_trace(foo, 0, 0, &print_stack_ops, 0)`, `<asm/stacktrace.h>`. Integration/risk/study: stack unwinding callback signatures vary heavily by arch/kernel.

## `sources/systemtap/runtime/linux/autoconf-save-stack-trace.c`
Purpose: detects the alternate `dump_trace()` signature that includes an extra zero argument before `&print_stack_ops`. Key symbols/deps: same stack-trace setup as the previous file. Integration/risk/study: paired mutually exclusive probe for unwind compatibility.

## `sources/systemtap/runtime/linux/autoconf-set_fs.c`
Purpose: checks availability of `get_fs()` / `set_fs()` and `KERNEL_DS` / `USER_DS`. Key symbols/deps: `<linux/uaccess.h>`, simple save/swap/restore sequence. Integration/risk/study: critical because later kernels removed `set_fs`; `loc2c-runtime.h` adapts around this.

## `sources/systemtap/runtime/linux/autoconf-smpcall-4args.c`
Purpose: checks `smp_call_function_single()` 4-argument form. Key symbols/deps: `<linux/smp.h>`, call `(0, &foo, 0, 1)`. Integration/risk/study: SMP API compatibility selector.

## `sources/systemtap/runtime/linux/autoconf-smpcall-5args.c`
Purpose: checks `smp_call_function_single()` 5-argument form. Key symbols/deps: call `(0, &foo, 0, 1, 0)`. Integration/risk/study: complements the 4-arg probe.

## `sources/systemtap/runtime/linux/autoconf-stack-trace-save-regs.c`
Purpose: detects `stack_trace_save_regs()`. Key symbols/deps: `<linux/stacktrace.h>`, call with `struct pt_regs *r`. Integration/risk/study: newer stack capture API probe.

## `sources/systemtap/runtime/linux/autoconf-stacktrace_h.c`
Purpose: checks for `<asm/stacktrace.h>` and `struct stack_frame`. Key symbols/deps: `sizeof(struct stack_frame)`. Integration/risk/study: include/layout probe for unwinder code.

## `sources/systemtap/runtime/linux/autoconf-stacktrace_ops-int-address.c`
Purpose: detects `stacktrace_ops.address` callback returning `int` and accepting `reliable`. Key symbols/deps: `<asm/stacktrace.h>`, `struct stacktrace_ops ops = {.address=print_stack_address}`. Integration/risk/study: callback prototype drift directly affects compileability of unwind helpers.

## `sources/systemtap/runtime/linux/autoconf-stacktrace_ops-warning.c`
Purpose: checks whether `struct stacktrace_ops` has a `warning` member. Key symbols/deps: stack variable `t.warning = 0;`. Integration/risk/study: structure-layout probe for optional unwind callbacks.

## `sources/systemtap/runtime/linux/autoconf-syscall_get_args_3args.c`
Purpose: detects the 3-argument `syscall_get_arguments(task, regs, args)` form. Key symbols/deps: `<asm/syscall.h>`, `<asm/ptrace.h>`. Integration/risk/study: syscall argument extraction API changed across kernels.

## `sources/systemtap/runtime/linux/autoconf-task-state.c`
Purpose: probes the pre-rename `task_struct.state` field. Key symbols/deps: `<linux/sched.h>`, assigns `foo->state = 0`. Integration/risk/study: post-2021 kernels renamed/shrank this field; runtime must switch accordingly.

## `sources/systemtap/runtime/linux/autoconf-task-uid.c`
Purpose: checks direct `task_struct.uid` access. Key symbols/deps: `<linux/sched.h>`, assigns `foo->uid = 0`. Integration/risk/study: older task credential layout probe; newer kernels use `cred` helpers instead.

## `sources/systemtap/runtime/linux/autoconf-task_work-struct.c`
Purpose: detects original `struct task_work` plus 3-argument `init_task_work()`. Key symbols/deps: `<linux/task_work.h>`, stack `struct task_work work`. Integration/risk/study: task work API compatibility selector.

## `sources/systemtap/runtime/linux/autoconf-task_work_cancel_func.c`
Purpose: checks presence of `task_work_cancel_func`. Key symbols/deps: `<linux/task_work.h>`, global function pointer `c`. Integration/risk/study: used when runtime wants targeted task-work cancellation.

## `sources/systemtap/runtime/linux/autoconf-time32-old.c`
Purpose: checks for `struct old_timeval32`. Key symbols/deps: `<linux/time32.h>`. Integration/risk/study: time ABI compatibility for older 32-bit interfaces.

## `sources/systemtap/runtime/linux/autoconf-time32.c`
Purpose: checks for `struct compat_timeval`. Key symbols/deps: `<linux/time32.h>`. Integration/risk/study: pairs with the old-time32 probe.

## `sources/systemtap/runtime/linux/autoconf-timer_delete_sync.c`
Purpose: detects `timer_delete_sync()`. Key symbols/deps: `<linux/timer.h>`, helper `foo()`. Integration/risk/study: timer teardown API probe replacing/deviating from older delete helpers.

## `sources/systemtap/runtime/linux/autoconf-timerfd.c`
Purpose: verifies `<linux/timerfd.h>` exists even when syscall numbers may exist without headers. Key symbols/deps: include-only. Integration/risk/study: specifically protects against RHEL5-style mismatches.

## `sources/systemtap/runtime/linux/autoconf-trace-printk.c`
Purpose: checks availability of `trace_printk()`. Key symbols/deps: `<linux/kernel.h>`, `<linux/string.h>`, static format string. Integration/risk/study: trace output capability probe.

## `sources/systemtap/runtime/linux/autoconf-tracepoint-has-data.c`
Purpose: detects tracepoint registration APIs that accept callback data pointer, e.g. `register_trace_sched_process_fork(baz, NULL)`. Key symbols/deps: `<trace/events/sched.h>`, callback `baz(void *cb_data, ...)`. Integration/risk/study: tracepoint callback arity and data handling changed over time.

## `sources/systemtap/runtime/linux/autoconf-tracepoint-strings.c`
Purpose: checks for old string-based tracepoint registration functions `tracepoint_probe_register("foo", ...)`. Key symbols/deps: `<linux/tracepoint.h>`. Integration/risk/study: very old tracepoint API detector.

## `sources/systemtap/runtime/linux/autoconf-twa_resume.c`
Purpose: checks for `TWA_RESUME`. Key symbols/deps: `<linux/task_work.h>`, equality expression using the constant. Integration/risk/study: task work enqueue mode probe.

## `sources/systemtap/runtime/linux/autoconf-uaccess.c`
Purpose: verifies `<linux/uaccess.h>` exists. Key symbols/deps: include-only. Integration/risk/study: controls whether runtime can prefer that header over older `asm/uaccess.h`.

## `sources/systemtap/runtime/linux/autoconf-uapi-mount.c`
Purpose: checks for `<uapi/linux/mount.h>` and `MS_RDONLY`. Key symbols/deps: include and global `int foo = MS_RDONLY;`. Integration/risk/study: mount flag header layout probe.

## `sources/systemtap/runtime/linux/autoconf-udelay_simple.c`
Purpose: detects `udelay_simple()`. Key symbols/deps: `<asm/delay.h>`, `foo(unsigned long long usecs)`. Integration/risk/study: session init may later resolve/export this symbol dynamically if not exported.

## `sources/systemtap/runtime/linux/autoconf-uidgid.c`
Purpose: verifies both `<linux/cred.h>` and `<linux/uidgid.h>` are available. Key symbols/deps: include-only. Integration/risk/study: prerequisite for namespace/user ID translation helpers.

## `sources/systemtap/runtime/linux/autoconf-unwind-stack-trace.c`
Purpose: checks availability of low-level unwind API: `unwind_start`, `unwind_done`, `unwind_get_return_address`, `unwind_next_frame`. Key symbols/deps: `<asm/unwind.h>`. Integration/risk/study: stack walking backend probe for architectures exposing unwind state machines.

## `sources/systemtap/runtime/linux/autoconf-uprobes-cb-data.c`
Purpose: detects `uprobe_consumer.handler` signature with trailing `__u64 *data`. Key symbols/deps: guarded by uprobes config, assigns `uc.handler = handler`. Integration/risk/study: uprobe callback ABI compatibility.

## `sources/systemtap/runtime/linux/autoconf-user-access-begin-2-args.c`
Purpose: checks `user_access_begin(ptr, size)` form. Key symbols/deps: `<linux/uaccess.h>`, returns its boolean result. Integration/risk/study: consumed by `loc2c-runtime.h` wrappers.

## `sources/systemtap/runtime/linux/autoconf-user-access-begin-3-args.c`
Purpose: checks `user_access_begin(mode, ptr, size)` form. Key symbols/deps: same header, explicit `mode`. Integration/risk/study: mutually exclusive API probe with the 2-arg variant.

## `sources/systemtap/runtime/linux/autoconf-user-access-end.c`
Purpose: checks `user_access_end()`. Key symbols/deps: `<linux/uaccess.h>`. Integration/risk/study: paired with `user_access_begin` probes for nofault access wrappers.

## `sources/systemtap/runtime/linux/autoconf-utrace-via-tracepoints.c`
Purpose: detects the set of tracepoints needed to emulate task finding without utrace. Key symbols/deps: `register_trace_sched_process_fork/exit/exec`, `register_trace_sys_enter/exit`, `CONFIG_TRACEPOINTS`, `<linux/task_work.h>`. Integration/risk/study: compile success means enough tracepoint surface exists, but comments note runtime may still return `ENOSYS` if unconfigured.

## `sources/systemtap/runtime/linux/autoconf-utrace-via-tracepoints2.c`
Purpose: same as previous, but for kernels where `sched_process_exit` gained `bool group_dead`. Key symbols/deps: altered callback signature for `__sched_process_exit`. Integration/risk/study: one more branch in tracepoint ABI compatibility.

## `sources/systemtap/runtime/linux/autoconf-vm-area-pte.c`
Purpose: checks `alloc_vm_area(PAGE_SIZE, NULL)`. Key symbols/deps: `<linux/vmalloc.h>`, returns `struct vm_struct *`. Integration/risk/study: vmalloc area allocation API probe.

## `sources/systemtap/runtime/linux/autoconf-walk-stack.c`
Purpose: checks whether `struct stacktrace_ops` has `walk_stack`. Key symbols/deps: assigns `t.walk_stack = print_context_stack`. Integration/risk/study: optional callback member probe for stack dumping.

## `sources/systemtap/runtime/linux/autoconf-x86-fs.c`
Purpose: verifies `struct pt_regs.fs` exists on i386. Key symbols/deps: `<asm/ptrace.h>`, designated initializer. Integration/risk/study: x86 register-layout probe.

## `sources/systemtap/runtime/linux/autoconf-x86-gs.c`
Purpose: verifies `struct pt_regs.gs` exists on i386. Key symbols/deps: same pattern as `fs`. Integration/risk/study: register-field compatibility.

## `sources/systemtap/runtime/linux/autoconf-x86-uniregs.c`
Purpose: checks unified x86 register naming with `.ax` on i386/x86_64. Key symbols/deps: `<asm/ptrace.h>`, `<linux/sched.h>`. Integration/risk/study: feeds `STAPCONF_X86_UNIREGS`, later used in `regs.c`.

## `sources/systemtap/runtime/linux/autoconf-x86-xfs.c`
Purpose: verifies `struct pt_regs.xfs` exists on i386. Key symbols/deps: `<asm/ptrace.h>`. Integration/risk/study: niche register-layout probe.

## `sources/systemtap/runtime/linux/common_session_state.h`
Purpose: defines translator-emitted global/session state accessors and init/exit helpers. Key symbols/deps: `DEFINE_SESSION_ATOMIC`, atomic counters like `session_state()`, `error_count()`, `skipped_count()`, optional `STP_ALIBI`/`STP_TIMING` arrays, `stp_session_init()`/`stp_session_exit()`, and optional `kallsyms_lookup_name("udelay_simple")` resolution. Integration/risk/study: central runtime session bookkeeping; risks are bounds assumptions on `STP_PROBE_COUNT`, NULL-returning stat allocators, and conditional dependence on autoconf macros around `udelay_simple`.

## `sources/systemtap/runtime/linux/compat_net.h`
Purpose: supplies missing networking constants on older kernels. Key symbols/deps: fallback definitions for `SYS_SENDMMSG`, `SHUT_RD`, `SHUT_WR`, `SHUT_RDWR` after including `<linux/net.h>`. Integration/risk/study: purely header-level compatibility shim; safe because it only defines absent macros.

## `sources/systemtap/runtime/linux/compat_structs.h`
Purpose: provides architecture-specific compat ABI structs absent from old public headers. Key symbols/deps: `stack_32_t`/`stack_t32`, multiple `compat_siginfo_t` definitions for `__powerpc64__`, `__s390x__`, `__aarch64__`, and `<asm/ia32.h>` include for `__x86_64__`. Integration/risk/study: critical for mixed 32/64-bit task inspection; risk is ABI drift because these structs must match kernel/user compat layouts exactly.

## `sources/systemtap/runtime/linux/compat_unistd.h`
Purpose: enormous syscall-number compatibility shim across kernels and architectures. Key symbols/deps: default `__NR_*` definitions to sentinel `__NR_syscall_max + 1`, large `__NR_ia32_*` table for `__x86_64__`, and `__NR_compat_*` mappings for x86_64, ppc64, s390x, aarch64, plus ia64 special case. Integration/risk/study: enables generated/runtime code to reference syscall numbers uniformly; main risk is silent “missing syscall” behavior via sentinel values and architecture/version-specific exceptions.

## `sources/systemtap/runtime/linux/copy.c`
Purpose: implements non-sleeping user-memory copy helpers for the runtime. Key symbols/deps: `_stp_strncpy_from_user()` delegates to `_stp_deref_string_nofault`; `_stp_copy_from_user()` uses `pagefault_disable()`, `stp_user_access_begin/end()`, `lookup_bad_addr()`, and `__copy_from_user_inatomic()`. Integration/risk/study: foundational for safe probe-time user reads; note the guarantee that destination is not modified on failure and that access is strictly nofault/non-blocking.

## `sources/systemtap/runtime/linux/debug.h`
Purpose: declares debug/logging macros layered over `_stp_dbug()` and `printk()`. Key symbols/deps: always-on `_dbug` and `errk`, optional families `dbug_trans`, `dbug_otf`, `dbug_uprobes`, `dbug_unwind`, `dbug_task`, `dbug_task_vma`, `dbug_sym`, `dbug_tp` gated by compile-time `DEBUG_*`. Integration/risk/study: macro-only instrumentation surface; debug activation is controlled externally with translator/compiler defines.

## `sources/systemtap/runtime/linux/io.c`
Purpose: implements warnings, errors, and debug message emission. Key symbols/deps: `_stp_vlog()` routes WARN/ERROR to `_stp_ctl_log_werr()` and DBUG to per-CPU print buffers via `_stp_print_trylock_irqsave()`, `_stp_reserve_bytes()`, `__stp_print_flush()`, and `_stp_log_pcpu`; wrappers `_stp_warn`, `_stp_error`, `_stp_softerror`, `_stp_dbug`, `_stp_exit`. Integration/risk/study: central operator-facing diagnostics path; study lockless/reentrant logging constraints and note `_stp_error()` also transitions the session toward exit.

## `sources/systemtap/runtime/linux/itrace.c`
Purpose: implements user-space instruction tracing via the old `utrace` API, with heavy PowerPC-specific single-step handling. Key symbols/deps: `struct itrace_info`, `usr_itrace_report_*` callbacks, `utrace_ops`, attach/detach in `create_itrace_info()`, global list `usr_itrace_info`, `spinlock_t itrace_lock`, PPC atomic-sequence breakpoint helpers like `handle_ppc_atomic_seq()`. Integration/risk/study: runtime backend for instruction tracing on supported kernels; risks are high because it depends on obsolete utrace internals, task lifetime/RCU correctness, arch quirks, and handwritten user-text breakpoint patching on PPC.

## `sources/systemtap/runtime/linux/kprobes.c`
Purpose: main compatibility and lifecycle layer for kprobes/kretprobes. Key symbols/deps: `struct stap_kprobe`, `struct stap_kprobe_probe`, address relocation via `_stp_kmodule_relocate()`, symbolic resolution using `kallsyms_on_each_symbol`/`module_kallsyms_on_each_symbol`, register/unregister helpers, batch unregister with `unregister_kprobes/unregister_kretprobes`, conditional enable/disable for on-the-fly probes, and symbol callback plumbing. Integration/risk/study: core probe registration engine; study the interaction between autoconf macros, symbol-name fallback, pre-3.11 `symbol_name` string duplication workaround, missed-hit accounting, and module load/unload refresh behavior.

## `sources/systemtap/runtime/linux/loc2c-runtime.h`
Purpose: large Linux-specific runtime support layer for generated probe code, especially register access and safe memory dereference/store. Key symbols/deps: register access macros (`k_fetch_register`, `u_fetch_register`), user-regset compatibility paths, `stp_user_access_begin/end`, segment-aware `__stp_get_either`/`__stp_put_either`, nofault dereference/store helpers (`_stp_deref*`, `_stp_store_deref*`, `kderef`, `uderef`, `kread`, `uwrite`), string/buffer helpers, and fallbacks for missing `pagefault_disable`. Integration/risk/study: this is the main probe-time memory safety substrate; risks center on subtle kernel-version differences around `set_fs`, user-access APIs, compat tasks, and fault suppression semantics.

## `sources/systemtap/runtime/linux/map_list.h`
Purpose: abstracts Linux list/hlist APIs behind map-runtime-friendly names. Key symbols/deps: aliases like `mlist_head`, `INIT_MLIST_HEAD`, `mhlist_add_head`, `mhlist_for_each_entry`, plus tiny `list_next()` / `list_prev()` helpers. Integration/risk/study: thin wrapper layer used by map code to reduce platform-specific branching.

## `sources/systemtap/runtime/linux/map_runtime.h`
Purpose: implements per-CPU and aggregate map allocation/destruction/initialization. Key symbols/deps: `struct pmap`, `_stp_map_new`, `_stp_pmap_new`, `_stp_map_init`, `_stp_map_del`, `_stp_pmap_del`, percpu accessors using `per_cpu_ptr`, node pools and hash buckets initialized with list wrappers. Integration/risk/study: core aggregation/map storage backend; important risks are CPU hotplug assumptions, large preallocation behavior, and failure cleanup across per-CPU allocations.

## `sources/systemtap/runtime/linux/namespaces.h`
Purpose: helpers for querying task IDs and user IDs in target namespaces. Key symbols/deps: enums `PIDINFOTYPE` and `USERINFOTYPE`, `get_task_from_pid()`, `get_pid_namespace()`, `_stp_task_struct_valid()`, `from_target_pid_ns()`, `get_user_namespace()`, `from_target_user_ns()`, with `rcu_read_lock()` and reference counting via `get_task_struct`, `get_pid_ns`, `get_user_ns`. Integration/risk/study: used when probes need namespace-relative identity translation; correctness depends on RCU/lifetime discipline and on validating that an arbitrary pointer is a real task before deeper dereferences.

## `sources/systemtap/runtime/linux/netfilter.c`
Purpose: compatibility shim reintroducing global-style `nf_register_hook()` / `nf_unregister_hook()` when kernels only expose netns-aware APIs. Key symbols/deps: `for_each_net`, `nf_register_net_hook`, `nf_unregister_net_hook`, rollback logic on partial failure. Integration/risk/study: lets higher-level netfilter probe code keep a uniform registration model; risk is semantic mismatch because “global hooks” are emulated by iterating current namespaces.

## `sources/systemtap/runtime/linux/perf.c`
Purpose: initializes, tears down, and reads perf-based probes/counters. Key symbols/deps: `_stp_perf_init`, `_stp_perf_del`, `_stp_perf_init_n`, `_stp_perf_read_init`, `_stp_perf_read`, `struct stap_perf_probe`, `perf_event_create_kernel_counter`, percpu event arrays for system-wide mode, per-thread event for task mode, workqueue path for privileged system-wide registration. Integration/risk/study: runtime backend for perf probes; notable risks are capability-sensitive initialization, architecture/kernel-specific unsupported errors normalized to warnings, and separate life cycles for system-wide versus per-thread counters.

## `sources/systemtap/runtime/linux/perf.h`
Purpose: declares the perf probe descriptor and perf runtime entry points. Key symbols/deps: `struct stap_perf_probe` containing `perf_event_attr`, callback, probe metadata, `events`/`per_thread_event` union, `system_wide`, `task_finder`, `cb_lock`. Integration/risk/study: central type shared by perf builder/runtime; layout choices directly match logic in `perf.c`.

## `sources/systemtap/runtime/linux/perf_event_counter_context.c`
Purpose: detects `perf_event_create_kernel_counter(..., callback, context)` with trailing context pointer. Key symbols/deps: wrapper `pref_ec_context(...)`. Integration/risk/study: autoconf result influences the call form used in `perf.c`.

## `sources/systemtap/runtime/linux/perf_probe_handler_nmi.c`
Purpose: detects older perf overflow callback signature including `int nmi`. Key symbols/deps: static `enter_perf_probe(struct perf_event *, int nmi, struct perf_sample_data *, struct pt_regs *)`, exported as `perf_overflow_handler_t callback`. Integration/risk/study: callback ABI probe.

## `sources/systemtap/runtime/linux/perf_read.h`
Purpose: provides `_stp_perf_read_init` / `_stp_perf_read` declarations or inert stubs depending on `_HAVE_PERF_`. Key symbols/deps: conditional compilation only. Integration/risk/study: lets code reference perf-read entry points even when perf support is omitted.

## `sources/systemtap/runtime/linux/print.c`
Purpose: implements the per-CPU print buffer, flushing, reservation, and formatted/binary output path used by probes. Key symbols/deps: `struct _stp_log`, `_stp_log_pcpu`, `_stp_print_trylock_irqsave()` with IRQ disable and NMI reentrancy handling, `_stp_print_init/cleanup/flush`, `_stp_reserve_bytes`, `_stp_print_binary`, `_stp_printf`, `_stp_print`, `_stp_print_char`, `_stp_print_kernel_info`. Integration/risk/study: this is the runtime’s high-throughput transport-facing output buffer; the important study area is synchronization under probe/NMI context and the assumption that only initially online CPUs get backing buffers.

## `sources/systemtap/runtime/linux/probe_lock.h`
Purpose: defines multi-lock acquisition/release helpers for probe-side locking with timeout/skip behavior. Key symbols/deps: `struct stp_probe_lock`, `stp_lock_probe()`, `stp_unlock_probe()`, optional timing counters, `MAXTRYLOCK`, `TRYLOCKDELAY`, and `skipped_count()`. Integration/risk/study: protects generated probe critical sections while avoiding indefinite spinning; on contention exhaustion it increments skip counters and unwinds already acquired locks.

## `sources/systemtap/runtime/linux/regs-ia64.c`
Purpose: IA64-specific register fetch/store support, especially stacked register access through unwind state and BSP calculations. Key symbols/deps: `ia64_stap_get_arbsp()`, `bspcache` macro, `__ia64_fetch_register`, `ia64_fetch_register`, `ia64_store_register`, use of `unw_init_running`, `unw_get_bsp`, `ia64_rse_skip_regs`, `ia64_getreg(_IA64_REG_AR_BSP)`. Integration/risk/study: architecture-specialized backend used by generic register-access code; high risk due to unwinder dependence and IA64 register-stack engine semantics.

## `sources/systemtap/runtime/linux/regs.c`
Purpose: architecture-specific `pt_regs` access/printing utilities and generic probe/return-probe address helpers. Key symbols/deps: `_stp_ret_addr_r`, `_stp_probe_addr`, `_stp_probe_addr_r`, many `_stp_print_regs()` variants for x86_64, i386, ia64, ppc64, aarch64, arm, s390, mips, with autoconf-controlled field naming like `STAPCONF_X86_UNIREGS`. Integration/risk/study: debugging/diagnostic backbone for register dumps and probe address extraction; main study point is how compile-time feature probes feed per-arch field selection and avoid struct-layout breakage.
