## `sources/bpf-next/kernel/context_tracking.c`
Purpose: per-CPU context-tracking state machine for RCU, idle, user/guest, IRQ, and NMI transitions. It lets RCU treat idle/userspace/guest execution as extended quiescent states.

Important symbols/configuration:
- `DEFINE_PER_CPU(struct context_tracking, context_tracking)` is the core state.
- `CONFIG_CONTEXT_TRACKING_IDLE` enables `ct_idle_enter/exit`, `ct_irq_enter/exit`, `ct_nmi_enter/exit`, and the `ct_kernel_enter/exit[_state]` EQS transitions.
- `CONFIG_CONTEXT_TRACKING_USER` adds `__ct_user_enter/__ct_user_exit`, `context_tracking_key`, recursion tracking, tracepoints, and CPU activation via `ct_cpu_track_user()`.

Dependencies/integration:
- Heavy coupling to RCU (`rcu_is_watching_curr_cpu`, `rcu_task_enter/exit`, deferred QS helpers), IRQ/NMI state, tracing, and vtime accounting.
- Exported entry points are intended for low-level arch entry/exit and idle code.

Risks:
- Call ordering is fragile: many paths require IRQs disabled and `noinstr` discipline.
- Nesting fields (`nesting`, `nmi_nesting`, recursion) are manually maintained; imbalance can silently corrupt RCU state.
- Obsolete wrappers (`ct_user_enter/exit`, `*_callable`) explicitly document unsafe tracing/lockdep interactions.

Study notes:
- Follow the transition pairs: `ct_kernel_exit_state()` clears RCU watching, `ct_kernel_enter_state()` restores it.
- The `ct->active` fast path distinction is important: some CPUs track state without full RCU/vtime work.

## `sources/bpf-next/kernel/cpu.c`
Purpose: CPU hotplug core, including the hotplug state machine, AP/BP synchronization, sysfs controls, SMT coordination, and global CPU mask bookkeeping.

Important symbols/configuration:
- `struct cpuhp_cpu_state` stores per-CPU hotplug progress, rollback, AP thread state, and sync completions.
- `struct cpuhp_step cpuhp_hp_states[]` defines the ordered hotplug state machine and callback table.
- `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, `CONFIG_HOTPLUG_SMT`, `CONFIG_HOTPLUG_PARALLEL`, and `CONFIG_PM_SLEEP_SMP` each unlock major subsystems.

Dependencies/integration:
- Integrates with scheduler, RCU, timers, workqueues, IRQ affinity, stop_machine, sysfs/device hotplug, suspend/hibernate, and architecture-specific `__cpu_up/__cpu_disable/__cpu_die` hooks.
- Exposes public synchronization APIs like `cpus_read_lock()/cpus_write_lock()` and dynamic callback registration via `__cpuhp_setup_state*()`.

Risks:
- Rollback logic is complex; failures in “must not fail” states are only warned about and can leave the system in limbo.
- AP/BP synchronization uses multiple state channels (`done_up/down`, `ap_sync_state`, kthreads), so ordering bugs are high impact.
- Several paths special-case partially-online CPUs, frozen tasks, SMT siblings, and sysfs state targets.

Study notes:
- Read around `cpuhp_set_state()`, `cpuhp_reset_state()`, `cpuhp_next_state()`, and `cpuhp_invoke_callback()` first.
- The `cpuhp_hp_states[]` table is the map for understanding bringup/teardown sequencing.

## `sources/bpf-next/kernel/cpu_pm.c`
Purpose: raw-notifier-based CPU and CPU-cluster power-management notifications, including suspend/resume syscore integration.

Important symbols/configuration:
- `cpu_pm_notifier` wraps a `raw_notifier_head` plus a `raw_spinlock_t` to stay safe in idle/RT-sensitive contexts.
- Entry points: `cpu_pm_enter/exit()` and `cpu_cluster_pm_enter/exit()`.
- `CONFIG_PM` registers a `syscore` object that emits CPU/cluster PM notifications on suspend/resume.

Dependencies/integration:
- Uses raw notifier chains, RCU read-side protection for non-robust notifications, and robust notifier calls for entry paths that need rollback events.
- Intended for low-level state save/restore users such as timers, interrupt controller state, or CPU-local coprocessor context.

Risks:
- Callers must have interrupts disabled and maintain strict pairing.
- Robust enter/failed-enter semantics mean notifier implementations must tolerate partial progress.

Study notes:
- The distinction between `cpu_pm_notify()` and `cpu_pm_notify_robust()` is the key design detail.

## `sources/bpf-next/kernel/crash_core.c`
Purpose: core crash dump/kexec support: vmcoreinfo copying, crash-time kexec jump, ELF core header construction, reserved-memory resizing, per-CPU crash notes, and hotplug-aware crash-image updates.

Important symbols/configuration:
- `crash_notes` stores per-CPU ELF notes; initialized by `crash_notes_memory_init()`.
- `__crash_kexec()` performs the actual crash-kernel handoff after saving vmcoreinfo and shutting down the machine.
- `crash_prepare_elf64_headers()` builds PT_NOTE/PT_LOAD headers from CPUs and `struct crash_mem`.
- `CONFIG_CRASH_DUMP` gates dump-path logic; `CONFIG_CRASH_HOTPLUG` adds live crash-image updates for CPU/memory hotplug.

Dependencies/integration:
- Tied to `kexec`, crash resources, ELF note helpers, vmcoreinfo, CPU hotplug (`cpuhp_setup_state_nocalls()`), memory notifiers, and arch-specific protect/unprotect/update hooks.
- Hotplug path assumes the loaded crash image contains mutable segments such as `elfcorehdr`.

Risks:
- Crash path uses low-level locking and panic arbitration; mis-ordering here is fatal.
- `crash_exclude_mem_range()` mutates sorted ranges in place and may split ranges; callers must provision `max_nr_ranges`.
- Hotplug update support depends on architecture guarantees about writable/excluded segments.

Study notes:
- `crash_exclude_mem_range()` and `crash_handle_hotplug_event()` are the best concentrated logic to study.
- `kexec_should_crash()` explains when panic/oops paths invoke crash kexec immediately.

## `sources/bpf-next/kernel/crash_core_test.c`
Purpose: KUnit coverage for `crash_exclude_mem_range()`, especially single-range geometry cases and regressions from prior bugs.

Important symbols/configuration:
- Helpers: `create_crash_mem()`, `assert_ranges_equal()`, `run_exclude_test_case()`.
- Data-driven suites: `exclude_single_range_test_data[]` and `exclude_range_regression_test_data[]`.
- Registered as `crash_exclude_mem_range_tests` via `kunit_test_suite()`.

Dependencies/integration:
- Depends on `struct crash_mem`, `struct range`, and the in-place mutation contract of `crash_exclude_mem_range()`.
- Uses KUnit allocation/assert macros and compound-literal expected ranges.

Risks:
- Error-path assertions only validate return code and unchanged `nr_ranges`, not partial content.
- The test runner logs each case but stops the enclosing test on first failing `KUNIT_ASSERT`, so later cases in the same function are skipped after a failure.

Study notes:
- The “single excluded range vs single existing range” matrix is a compact specification for the algorithm’s boundary behavior.
- Regression case `2.2` is especially useful for understanding split/ENOMEM expectations.

## `sources/bpf-next/kernel/crash_dump_dm_crypt.c`
Purpose: capture dm-crypt keys into crash-kernel memory during kexec load, and restore/reuse them through configfs and keyrings in crash-dump scenarios.

Important symbols/configuration:
- `struct dm_crypt_key` and `struct keys_header` define the serialized format.
- `dm_crypt_keys_addr` is boot-param controlled via `early_param("dmcryptkeys", ...)`.
- Main paths: `crash_load_dm_crypt_keys()`, `restore_dm_crypt_keys_to_thread_keyring()`, `build_keys_header()`.
- Configfs subsystem `crash_dm_crypt_keys` exposes per-key `description` plus group attributes `count`, `reuse`, and `restore`.

Dependencies/integration:
- Integrates with kernel keyrings (`request_key`, `lookup_user_key`, `key_create_or_update`), crash image buffers, oldmem reads, and configfs.
- Uses arch crash-resource protect/unprotect helpers when reading from reserved crash memory.

Risks:
- Global mutable state (`key_count`, `keys_header`, `is_dm_key_reused`, `restore`) is not obviously serialized here.
- `config_keys_make_item()` checks `key_count > KEY_NUM_MAX`, so the visible code permits creation when `key_count == KEY_NUM_MAX`.
- `restore_dm_crypt_keys_to_thread_keyring()` consumes `keyring_ref` via `add_key_to_keyring()`, so reuse assumptions around the ref are subtle.

Study notes:
- Separate the two modes: normal kernel loads keys into the crash image; kdump kernel restores or reuses them.
- Configfs drives the whole workflow; `build_keys_header()` walks child items and resolves descriptions into real key payloads.

## `sources/bpf-next/kernel/crash_reserve.c`
Purpose: parse `crashkernel=` command lines and reserve crash kernel memory, optional low memory, and optional CMA-backed crash memory.

Important symbols/configuration:
- Parsers: `parse_crashkernel_mem()`, `parse_crashkernel_simple()`, `parse_crashkernel_suffix()`, `parse_crashkernel()`.
- Resources: global `crashk_res` and `crashk_low_res`.
- Reservation helpers: `reserve_crashkernel_generic()`, `reserve_crashkernel_low()`, `reserve_crashkernel_cma()`.

Dependencies/integration:
- Uses `memparse`, `memblock_phys_alloc_range`, `kmemleak_ignore_phys`, CMA APIs, I/O resource insertion, and arch-defined crash address limits.
- `CONFIG_ARCH_HAS_GENERIC_CRASHKERNEL_RESERVATION` enables generic reservation flow and `,high/,low/,cma` suffix parsing.

Risks:
- Parser behavior depends on “last matching crashkernel=” occurrence and suffix filtering.
- Reservation retry/fallback logic between low/high memory is subtle and architecture-dependent.
- The code intentionally rounds total RAM for parsing heuristics; that can affect which range selector matches.

Study notes:
- The split between parsing and actual reservation is clean; read `parse_crashkernel()` then `reserve_crashkernel_generic()`.
- `get_last_crashkernel()` explains how multiple command-line instances interact.

## `sources/bpf-next/kernel/cred.c`
Purpose: core credential lifecycle management for tasks: allocation, copy-on-change, fork/exec handling, commit/abort, RCU reclamation, and filesystem/security comparisons.

Important symbols/configuration:
- `cred_jar` slab cache backs `struct cred`.
- Core APIs: `prepare_creds()`, `prepare_exec_creds()`, `commit_creds()`, `abort_creds()`, `prepare_kernel_cred()`, `copy_creds()`, `get_task_cred()`.
- Reclamation path is `__put_cred()` → `put_cred_rcu()`.

Dependencies/integration:
- Tied to LSM hooks, keyrings, user namespaces, group info, ucounts/RLIMIT_NPROC accounting, proc connector notifications, and RCU pointer replacement.
- `commit_creds()` updates both `task->real_cred` and `task->cred` together.

Risks:
- Refcount and namespace/accounting symmetry is critical; leaks or premature drops would be catastrophic.
- `commit_creds()` includes ordering for dumpability vs ptrace visibility; that barrier is security-sensitive.
- `copy_creds()` has divergent behavior for thread sharing vs new user namespaces.

Study notes:
- The main lifecycle is `prepare_*` → mutate fields/LSM state → `commit_creds()` or `abort_creds()`.
- `cred_cap_issubset()` is the key privilege-change test that drives dumpability reset logic.

## `sources/bpf-next/kernel/debug/Makefile`
Purpose: build wiring for the kernel debugger core.

Important symbols/configuration:
- `obj-$(CONFIG_KGDB)` builds `debug_core.o` and `gdbstub.o`.
- `obj-$(CONFIG_KGDB_KDB)` adds the `kdb/` subdirectory.

Dependencies/integration:
- The file is the switchboard between the generic KGDB core and the optional KDB shell.

Risks:
- Minimal; behavior is entirely Kconfig-driven.

Study notes:
- This Makefile shows the layering: KGDB base first, KDB as an optional frontend.

## `sources/bpf-next/kernel/debug/debug_core.c`
Purpose: central KGDB/KDB runtime: debugger entry/exit, CPU rendezvous, breakpoint management, I/O module registration, panic/reboot/sysrq hooks, and console forwarding.

Important symbols/configuration:
- Global state: `kgdb_info[]`, `kgdb_connected`, `kgdb_active`, `dbg_io_ops`, `dbg_kdb_mode`, `kgdb_break[]`.
- Entry paths: `kgdb_handle_exception()`, `kgdb_nmicallback()`, `kgdb_nmicallin()`, `kgdb_breakpoint()`.
- Breakpoint helpers: `dbg_set_sw_break()`, `dbg_activate_sw_breakpoints()`, `dbg_remove_all_break()`.
- Early params: `nokgdbroundup`, `kgdbcon`, `kgdbwait`.

Dependencies/integration:
- Integrates with architecture KGDB hooks, SMP/NMI roundups, KDB, the GDB remote stub, sysrq, reboot notifiers, tracing, watchdog touching, and security lockdown.
- Uses raw spinlocks plus `atomic_t` state to coordinate a single debugger master and parked slave CPUs.

Risks:
- Recursive exception handling is intentionally harsh; some cases panic after clearing all breakpoints.
- SMP rendezvous waits on CPU counts and can time out, leaving partial debugger participation.
- Correctness depends on arch hooks for breakpoint install/remove, single-step, and hardware break handling.

Study notes:
- `kgdb_cpu_enter()` is the main control loop and worth reading end-to-end.
- The master/slave split and `dbg_master_lock`/`dbg_slave_lock` explain how all CPUs are frozen during a session.

## `sources/bpf-next/kernel/debug/debug_core.h`
Purpose: private interface between the debug core and debugger frontends/stubs.

Important symbols/configuration:
- `struct kgdb_state` carries exception metadata, active CPU, target thread, regs, and NMI send synchronization.
- `struct debuggerinfo_struct` is the per-CPU debugger snapshot shared with the core.
- Declares breakpoint helpers, `dbg_io_get_char()`, GDB stub APIs, and KDB hooks.
- Defines control flags like `DCPU_WANT_MASTER`, `DCPU_IS_SLAVE`, and special return codes `DBG_PASS_EVENT` / `DBG_SWITCH_CPU_EVENT`.

Dependencies/integration:
- Included by `debug_core.c`, `gdbstub.c`, and KDB code.

Risks:
- The flag values and shared structs are concurrency-critical ABI within the debugger subsystem.

Study notes:
- Use this header as the map before reading `debug_core.c` and `gdbstub.c`.

## `sources/bpf-next/kernel/debug/gdbstub.c`
Purpose: implementation of the KGDB GDB remote protocol stub: packet I/O, register/memory access, thread enumeration, breakpoint packets, continue/single-step, and detach/reboot handling.

Important symbols/configuration:
- Buffers: `remcom_in_buffer`, `remcom_out_buffer`, `gdb_regs`.
- Packet helpers: `get_packet()`, `put_packet()`, `gdbstub_msg_write()`.
- Conversion helpers: `kgdb_mem2hex()`, `kgdb_hex2mem()`, `kgdb_hex2long()`, `kgdb_ebin2mem()`.
- Main dispatcher: `gdb_serial_stub()`.

Dependencies/integration:
- Uses `dbg_io_ops` from the core, architecture register adapters (`dbg_get_reg`, `dbg_set_reg`, `kgdb_arch_handle_exception`), KDB polling hooks when enabled, and task lookup/thread shadowing across CPUs.
- Handles both software and hardware breakpoint packets via core helpers plus `arch_kgdb_ops`.

Risks:
- Packet parsing is low-level and stateful; malformed input or thread-switch requests can hit subtle paths.
- Thread IDs expose “shadow” idle/CPU contexts using negative remapped IDs, which is easy to misread.
- Memory/register writes directly target kernel state and rely on nofault copy helpers plus arch cache flush assumptions.

Study notes:
- Start with packet handlers for `g`, `m`, `q`, `H`, `Z/z`, `c/s`.
- `gdbstub_state()` is the bridge for KDB-to-GDB transitions.

## `sources/bpf-next/kernel/debug/kdb/Makefile`
Purpose: build rules for KDB sources and generated command table.

Important symbols/configuration:
- Builds `kdb_io.o`, `kdb_main.o`, `kdb_support.o`, `kdb_bt.o`, `gen-kdb_cmds.o`, `kdb_bp.o`, `kdb_debugger.o`, plus optional `kdb_keyboard.o`.
- Generates `gen-kdb_cmds.c` from `kdb_cmds` using an AWK script.

Dependencies/integration:
- The generator emits `kdb_cmds[]` strings compiled into the KDB subsystem.

Risks:
- Build-time code generation means changes to `kdb_cmds` affect compiled command help/registration indirectly.

Study notes:
- The AWK rule is the only nontrivial logic here; it synthesizes static `__initdata` command strings.

## `sources/bpf-next/kernel/debug/kdb/kdb_bp.c`
Purpose: architecture-independent KDB breakpoint command handling, including software/hardware breakpoint creation, enable/disable/clear, and single-step interaction.

Important symbols/configuration:
- Global table `kdb_breakpoints[KDB_MAXBPT]`.
- Core helpers: `_kdb_bp_install()`, `_kdb_bp_remove()`, `kdb_bp_install()`, `kdb_bp_remove()`.
- User commands: `bp`, `bph`, `bl`, `bc`, `be`, `bd`, `ss`, registered in `kdb_initbptab()`.

Dependencies/integration:
- Uses KGDB breakpoint helpers for software breakpoints and `arch_kgdb_ops` for hardware breakpoints.
- Interacts with KDB session state bits like `DOING_SS` and `SSBPT`.

Risks:
- Delayed breakpoint logic around single-step is subtle and stateful.
- Hardware-breakpoint type parsing is limited and shares address-space conflict checks with software breakpoints.

Study notes:
- Distinguish KDB’s breakpoint table from KGDB’s lower-level `kgdb_break[]`; KDB is a frontend policy layer over those primitives.

## `sources/bpf-next/kernel/debug/kdb/kdb_bt.c`
Purpose: KDB stack-trace commands for current task, arbitrary task, all tasks, and per-CPU current tasks.

Important symbols/configuration:
- `kdb_show_stack()` selects either local `show_stack()` or remote-CPU backtrace via `kdb_dump_stack_on_cpu()`.
- Main command handler `kdb_bt()` implements `bt`, `btp`, `btt`, `bta`, and `btc`.
- `kdb_bt1()` performs per-task filtering and optional prompting.

Dependencies/integration:
- Uses task iteration, CPU/task mapping helpers, KDB process-state filtering, and watchdog touching during long traversals.
- Remote CPU backtraces rely on KGDB slave CPUs already being trapped in the debugger.

Risks:
- Remote stack dumping only works when the target CPU is stopped in debugger context.
- `bta` can iterate widely; prompt behavior and command interrupt handling matter for usability.

Study notes:
- `btc` is the most KGDB-specific path; `btp/btt` are simpler task-selection wrappers around the same traceback helper.
