## `sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-sigcontext.h`
- Purpose: compatibility header for Linux AArch64 signal/ptrace layouts covering SVE and SME/ZA state, used when system kernel headers do not provide the needed macros.
- Important symbols/configuration: `SVE_MAGIC`, `struct sve_context`, `struct user_sve_header`, `struct user_za_header`, VL/VQ bounds (`SVE_VQ_*`, `SVE_VL_*`), payload sizing/offset macros (`SVE_SIG_*`, `SVE_PT_*`, `ZA_PT_*`), and `SVE_PT_REGS_*` flag meanings.
- Dependencies/integration: relies on Linux UAPI types/macros already being visible (`_aarch64_ctx`, `__u16`, `PR_SVE_*`, `user_fpsimd_state`); guarded by `#ifndef SVE_SIG_ZREGS_SIZE` and `#ifndef ZA_PT_SIZE` so kernel-provided definitions win.
- Risks/study notes: this file is ABI-sensitive; any offset/size mistake corrupts sigcontext or regset decoding. Several comments document live/non-live SVE state rules and SSVE FFR zero semantics, which are easy to mishandle.

## `sources/binutils-gdb/gdb/nat/amd64-linux-siginfo.c`
- Purpose: converts `siginfo_t` between native amd64 ptrace layout and inferior-visible 32-bit or x32-compatible layouts.
- Important symbols/configuration: fixed `GDB_SI_SIZE` of 128 bytes; custom structs `nat_siginfo_t`, `compat_siginfo_t`, `compat_x32_siginfo_t`; field alias macros `cpt_si_*`; conversion routines `compat_siginfo_from_siginfo`, `siginfo_from_compat_siginfo`, `compat_x32_siginfo_from_siginfo`, `siginfo_from_compat_x32_siginfo`; dispatcher `amd64_linux_siginfo_fixup_common`.
- Dependencies/integration: depends on `<signal.h>` and `amd64-linux-siginfo.h`; assumes ptrace returns `nat_siginfo_t` unless GDB itself is built as x32 (`__ILP32__`).
- Risks/study notes: layout correctness is enforced with `static_assert`s. Signal-code-specific copying is selective; fields like `SEGV_BNDERR` bounds exist only for the native/compat path, not x32. The code uses raw `memcpy`/`memset`, so struct packing/alignment is part of the ABI contract.

## `sources/binutils-gdb/gdb/nat/amd64-linux-siginfo.h`
- Purpose: declares amd64 siginfo fixup modes and the common conversion entry point used by native Linux amd64 code.
- Important symbols/configuration: `enum amd64_siginfo_fixup_mode` with `FIXUP_32` and `FIXUP_X32`; `amd64_linux_siginfo_fixup_common`.
- Dependencies/integration: includes `<signal.h>` and uses `gdb_byte *` for the inferior buffer; comments explain the native-layout intermediate representation used by the `.c` file.
- Risks/study notes: the public contract is direction-sensitive (`native` vs inferior buffer) and depends on the caller selecting the correct mode for the inferior ABI.

## `sources/binutils-gdb/gdb/nat/amd64-linux.h`
- Purpose: supplies the amd64-hosted `-m32` Linux TLS GDT base constant.
- Important symbols/configuration: `static inline constexpr int i386_initial_tls_gdt = 12`.
- Dependencies/integration: explicitly documents that this is the amd64-host version of the constant described in `nat/i386-linux.h`.
- Risks/study notes: this constant is ABI/kernel-behavior knowledge; confusing it with the true i386 value (`6`) would break thread-area ptrace operations for 32-bit inferiors on amd64 kernels.

## `sources/binutils-gdb/gdb/nat/fork-inferior.c`
- Purpose: shared Unix inferior-launch path for GDB/GDBserver, covering argument vector construction, optional shell wrapping, fork/vfork, exec, and startup trap draining.
- Important symbols/configuration: `execv_argv` helper class; `escape_bang_in_quoted_argument`; `fork_inferior`; `startup_inferior`; fatal child-side helpers `trace_start_error*`; `START_INFERIOR_TRAPS_EXPECTED` logic is consumed from the header.
- Dependencies/integration: hooks into target/process abstractions (`prefork_hook`, `postfork_hook`, `target_wait`, `target_continue`, terminal handling, `get_exec_wrapper`, `startup_with_shell`, `get_inferior_cwd`); uses `gdb::argv_vec`/`gdb_argv` for argv ownership and tokenization.
- Risks/study notes: the vfork path is constrained to async-signal-safe child work before `exec`; the code carefully expands cwd before forking and restores `environ` after a vforked child. Shell quoting is subtle, especially for quotes and `!` in csh-like shells.

## `sources/binutils-gdb/gdb/nat/fork-inferior.h`
- Purpose: public interface for inferior creation/startup and the fork-related hooks shared between GDB and GDBserver.
- Important symbols/configuration: `START_INFERIOR_TRAPS_EXPECTED`, callback typedefs `traceme_ftype`, `init_trace_ftype`, `pre_trace_ftype`, `exec_ftype`, and declarations for `fork_inferior`, `startup_inferior`, hook functions, and `trace_start_error*`.
- Dependencies/integration: uses `gdb::function_view`, `ptid_t`, and `target_waitstatus`; comments document non-reentrancy due to vfork-sensitive state.
- Risks/study notes: callers must respect the hook sequencing and the expectation that `fork_inferior` may use `vfork`, which narrows what can safely happen in callbacks.

## `sources/binutils-gdb/gdb/nat/gdb_ptrace.h`
- Purpose: portability shim around ptrace headers, request constants, and calling conventions across BSD/System V/Linux/HP-UX variants.
- Important symbols/configuration: fallback `PT_*` request numbers, `PT_ATTACH`/`PT_DETACH`/`PT_SYSCALL`, and the `ptrace` macro wrapper that normalizes 4-arg vs 5-arg ABIs and optional `ptrace64`.
- Dependencies/integration: conditionally includes `<ptrace.h>` or `<sys/ptrace.h>`; relies on `PTRACE_TYPE_ARG*` macros from system headers or later headers.
- Risks/study notes: this file rewrites `ptrace` as a macro, so include order and ABI typedefs matter. Wrong fallback values or argument types would cause silent ptrace misbehavior.

## `sources/binutils-gdb/gdb/nat/gdb_thread_db.h`
- Purpose: thin abstraction layer over `thread_db.h`, with a bundled glibc fallback and typedefs for dynamically resolved libthread_db entry points.
- Important symbols/configuration: include-time switch between system `<thread_db.h>` and local `glibc_thread_db.h`; default `LIBTHREAD_DB_SO` and `LIBTHREAD_DB_SEARCH_PATH`; many `td_*_ftype` typedefs mirroring libthread_db functions.
- Dependencies/integration: used by code that dlopens/libthread_db and stores function pointers with exact signatures.
- Risks/study notes: signature drift is dangerous here. There is a duplicated `td_ta_delete_ftype` typedef near the end; it matches the same logical function but is worth noticing while reading.

## `sources/binutils-gdb/gdb/nat/glibc_thread_db.h`
- Purpose: bundled fallback declaration set for glibc/NPTL thread debugging when system `thread_db.h` is unavailable.
- Important symbols/configuration: full `td_err_e`, thread/event enums, event-set macros, opaque handle types, `td_thrinfo_t`, `td_notify_t`, `td_event_msg_t`, and prototypes for the libthread_db API.
- Dependencies/integration: depends on pthread, procfs, signal, and libc types; `gdb_thread_db.h` includes it as a compatibility substitute.
- Risks/study notes: this is effectively an ABI mirror of libthread_db. Type sizes, enum values, and struct layout must match the external library; otherwise dynamic calls succeed but decode data incorrectly.

## `sources/binutils-gdb/gdb/nat/i386-linux.c`
- Purpose: defines the runtime capability variable tracking `PTRACE_GETFPXREGS` support on the current Linux host.
- Important symbols/configuration: global `tribool have_ptrace_getfpxregs`, initialized to `TRIBOOL_UNKNOWN` when the build has `HAVE_PTRACE_GETFPXREGS`, otherwise `TRIBOOL_FALSE`.
- Dependencies/integration: implementation companion to `nat/i386-linux.h`; runtime users can downgrade/upgrade the tri-state after probing the kernel.
- Risks/study notes: the distinction between header support and kernel/CPU support is explicit; pre-SSE kernels/CPUs can still reject the request even when the macro exists.

## `sources/binutils-gdb/gdb/nat/i386-linux.h`
- Purpose: declares i386-native Linux TLS and FPXREGS capability constants/state.
- Important symbols/configuration: extern `tribool have_ptrace_getfpxregs`; `static inline constexpr int i386_initial_tls_gdt = 6`.
- Dependencies/integration: comments distinguish true i386 kernels from amd64 kernels running 32-bit inferiors, which use a different TLS GDT base.
- Risks/study notes: code that assumes the host/kernel flavor from the inferior ISA alone will get the TLS slot constant wrong.

## `sources/binutils-gdb/gdb/nat/linux-btrace.c`
- Purpose: Linux implementation of branch tracing using `perf_event`, supporting BTS and Intel PT collection, setup, teardown, and reads.
- Important symbols/configuration: CPU/vendor detection (`btrace_this_cpu`, `intel_supports_bts`), perf ring-buffer helpers (`perf_event_read`, `perf_event_read_all`), enable paths (`linux_enable_bts`, `linux_enable_pt`), read paths (`linux_read_bts`, `linux_read_pt`), and sysfs feature/config parsing for Intel PT.
- Dependencies/integration: gated by `HAVE_LINUX_PERF_EVENT_H` and `SYS_perf_event_open`; uses `linux_btrace_target_info`, `btrace_*` data/config types, regcache PC reads, `/proc/kallsyms`, `/sys/bus/event_source/devices/intel_pt/*`, and `scoped_fd`/`scoped_mmap`.
- Risks/study notes: this code is heavy on kernel ABI details and race handling. BTS reads retry because the kernel may still be appending records; PT delta reads are unsupported because `aux_head` wraps. Buffer size normalization to powers of two and mmap layout handling are critical.

## `sources/binutils-gdb/gdb/nat/linux-btrace.h`
- Purpose: declares Linux-specific branch-trace state and the target-facing enable/disable/read/config APIs.
- Important symbols/configuration: `perf_event_buffer` and `linux_btrace_target_info`, which extends `btrace_target_info` with perf attributes, file descriptor, mmap header, and trace buffer state.
- Dependencies/integration: includes `btrace-common.h`, `gdb-checked-static-cast.h`, and optionally `<linux/perf_event.h>`; the implementation file casts generic `btrace_target_info *` back to `linux_btrace_target_info *`.
- Risks/study notes: structure members are only present when perf support is compiled in, so callers must respect the same feature guards.

## `sources/binutils-gdb/gdb/nat/linux-namespaces.c`
- Purpose: Linux namespace utilities plus a dedicated mount-namespace helper process that performs filesystem operations when `setns` is needed but the main process is multithreaded.
- Important symbols/configuration: namespace discovery (`linux_ns_get_namespace`, `linux_ns_same`), message protocol enums `mnsh_msg_type`, async-signal-safe socket send/recv helpers, helper lifecycle (`linux_mntns_get_helper`, `mnsh_main`, `mnsh_maybe_mourn_peer`), and exported mount-namespace operations `linux_mntns_lstat/open_cloexec/unlink/readlink`.
- Dependencies/integration: uses `/proc/<pid>/ns/*`, `setns` or `__NR_setns`, UNIX socketpairs with `SCM_RIGHTS`, `fork`, and debug printing controlled by `debug_linux_namespaces`.
- Risks/study notes: the helper is explicitly constrained to async-signal-safe code because it is forked from a potentially multithreaded process. Protocol mismatch is treated as internal error. Namespace switching also tries user namespace first to improve privilege compatibility.

## `sources/binutils-gdb/gdb/nat/linux-namespaces.h`
- Purpose: public declarations for namespace comparison and mount-namespace-aware filesystem helpers.
- Important symbols/configuration: `debug_linux_namespaces`, `linux_namespaces_debug_printf`, `enum linux_ns_type`, and the exported `linux_ns_same` / `linux_mntns_*` functions.
- Dependencies/integration: consumers use this to probe namespace equality and access target files in another mount namespace without manual `setns` handling.
- Risks/study notes: the API intentionally mirrors libc calls but adds namespace context; callers still need to handle ordinary filesystem errors separately from namespace-transition failures.

## `sources/binutils-gdb/gdb/nat/linux-nat.h`
- Purpose: shared native-Linux LWP-layer declarations used by architecture-specific native code.
- Important symbols/configuration: `SYSCALL_SIGTRAP`, global `have_ptrace_getregset`, and callback/accessor declarations for enumerating LWPs, reading/writing arch-private LWP data, stop state, and forcing an LWP stop.
- Dependencies/integration: binds generic Linux-native support to target-specific LWP bookkeeping via externally provided functions like `for_each_lwp`, `lwp_arch_private_info`, and `linux_stop_lwp`.
- Risks/study notes: this header is mostly contract. Bugs usually come from clients violating the expected semantics of “stopped”, stop reason, or per-LWP arch-private ownership.

## `sources/binutils-gdb/gdb/nat/linux-osdata.c`
- Purpose: implements Linux “info os” data collection by scraping `/proc` and `/sys`, then serializing snapshots as XML.
- Important symbols/configuration: per-domain snapshotters for processes, process groups, threads, CPUs, file descriptors, sockets, SysV IPC, and modules; `osdata_table`; `common_getter`; exported `linux_common_xfer_osdata`; helper `linux_common_core_of_thread`.
- Dependencies/integration: depends heavily on procfs/sysfs formats, `linux_proc_get_stat_field`, passwd/group/name service APIs, and XML helpers like `string_xml_appendf`.
- Risks/study notes: parsing is text-format fragile by design. Many helpers trust current `/proc` layouts, numeric field positions, and kernel pseudo-files. Snapshot buffers are cached per request type only until the read completes.

## `sources/binutils-gdb/gdb/nat/linux-osdata.h`
- Purpose: declares the Linux OS-data transfer entry points.
- Important symbols/configuration: `linux_common_core_of_thread` and `linux_common_xfer_osdata`.
- Dependencies/integration: consumers pass annex strings like the names in `osdata_table` and read snapshot data incrementally by offset/length.
- Risks/study notes: the transfer API is streaming-oriented; callers need to restart at offset 0 to refresh a snapshot.

## `sources/binutils-gdb/gdb/nat/linux-personality.c`
- Purpose: RAII helper implementation that temporarily disables ASLR via Linux `personality(2)`.
- Important symbols/configuration: constructor/destructor of `maybe_disable_address_space_randomization`; fallback `ADDR_NO_RANDOMIZE` definition.
- Dependencies/integration: uses `<sys/personality.h>` and `safe_strerror`; intended to wrap inferior startup windows.
- Risks/study notes: the constructor probes current personality and only flips the bit if needed, then verifies the change. Failure is non-fatal and only warned about, so callers cannot assume ASLR was definitely disabled.

## `sources/binutils-gdb/gdb/nat/linux-personality.h`
- Purpose: declares the small RAII class that manages temporary ASLR disabling.
- Important symbols/configuration: `maybe_disable_address_space_randomization`, internal fields `m_personality_set` and `m_personality_orig`, deleted copy/assignment.
- Dependencies/integration: meant for stack allocation around operations that launch or prepare an inferior.
- Risks/study notes: lifetime controls restoration; accidental heap or overly broad scope would keep altered personality longer than intended.

## `sources/binutils-gdb/gdb/nat/linux-procfs.c`
- Purpose: Linux `/proc` helpers for thread/process state, names, stat-field parsing, thread enumeration for attach, executable path lookup, and one-time procfs warnings.
- Important symbols/configuration: `linux_proc_get_tgid`, `linux_proc_get_tracerpid_nowarn`, stopped/zombie/gone predicates, `linux_proc_get_stat_field`, `linux_proc_tid_get_name`, `linux_proc_attach_tgid_threads`, `linux_proc_pid_to_exec_file`.
- Dependencies/integration: consumes `/proc/<pid>/status`, `/proc/<pid>/task/*`, `/proc/<pid>/exe`, and `read_text_file_to_string`; attach enumeration uses `(lwp,starttime)` pairs to avoid PID-reuse confusion.
- Risks/study notes: procfs parsing is intentionally defensive around missing files and dead tasks. `linux_proc_get_stat_field` depends on finding the last `)` in `/proc/.../stat` to skip the `comm` field safely.

## `sources/binutils-gdb/gdb/nat/linux-procfs.h`
- Purpose: declarations and field-index constants for Linux procfs helpers.
- Important symbols/configuration: state/zombie/gone APIs, `LINUX_PROC_STAT_STATE`, `LINUX_PROC_STAT_STARTTIME`, `LINUX_PROC_STAT_PROCESSOR`, `linux_proc_attach_lwp_func`, `linux_proc_pid_to_exec_file`.
- Dependencies/integration: used throughout Linux-native code for attach diagnostics, thread naming, CPU/core lookup, and procfs-derived exec-file resolution.
- Risks/study notes: stat-field indices are hard-coded to procfs(5); wrong numbering would silently break consumers like core lookup and PID-reuse detection.

## `sources/binutils-gdb/gdb/nat/linux-ptrace.c`
- Purpose: Linux ptrace support utilities for diagnostics, feature probing, event-option enablement, and waitstatus interpretation.
- Important symbols/configuration: attach-failure reporting (`linux_ptrace_attach_fail_reason*`), ptrace option cache `supported_ptrace_options`, yama scope probe `get_ptrace_scope`, NX/PaX probe `linux_ptrace_test_ret_to_nx`, feature detection `linux_check_ptrace_features`, `linux_enable_event_reporting`, and waitstatus helpers.
- Dependencies/integration: uses procfs helpers, `linux-waitpid`, signal-state restoration, `ptrace`, and architecture-specific register access for the NX test on x86.
- Risks/study notes: feature probing actually forks and traces a child. The NX probe is intentionally invasive and warning-oriented. `supported_ptrace_options` is cached process-wide, so it assumes a single running kernel/behavior.

## `sources/binutils-gdb/gdb/nat/linux-ptrace.h`
- Purpose: Linux ptrace constant normalization and declarations for the support routines implemented in `linux-ptrace.c`.
- Important symbols/configuration: fallback definitions for `PTRACE_GETSIGINFO`, `PTRACE_GETREGSET`, `PTRACE_EVENT_*`, `PTRACE_O_*`, `PTRACE_O_EXITKILL`, FDPIC constants, `__WALL`, and architecture-specific `GDB_ARCH_IS_TRAP_BRKPT/HWBKPT` macros.
- Dependencies/integration: includes `nat/gdb_ptrace.h`; abstracts over kernel/header differences so generic Linux-native code can reason about stop causes and ptrace options uniformly.
- Risks/study notes: trap classification is architecture-specific because Linux kernels report `si_code` differently, especially on x86, PowerPC, and MIPS. Those macros are central to correct breakpoint/watchpoint discrimination.

## `sources/binutils-gdb/gdb/nat/linux-waitpid.c`
- Purpose: small Linux waitpid wrapper implementation plus human-readable wait-status formatting for debug output.
- Important symbols/configuration: `status_to_str` and `my_waitpid`.
- Dependencies/integration: uses `SYSCALL_SIGTRAP` from `linux-nat.h` and delegates to `gdb::waitpid`, which handles EINTR semantics centrally.
- Risks/study notes: `status_to_str` is for diagnostics only; it assumes a wait status has already been validated with the usual `WIF*` macros.

## `sources/binutils-gdb/gdb/nat/linux-waitpid.h`
- Purpose: declarations for the Linux waitpid wrapper and status formatter.
- Important symbols/configuration: `my_waitpid`, `status_to_str`.
- Dependencies/integration: shared by Linux-native ptrace/process code that wants EINTR-safe waits and debug logging.
- Risks/study notes: none beyond ordinary waitpid semantics; the abstraction is intentionally thin.

## `sources/binutils-gdb/gdb/nat/loongarch-hw-point.c`
- Purpose: architecture-generic LoongArch bookkeeping for hardware breakpoints and watchpoints, including register-slot allocation, refcounting, and trap-address matching.
- Important symbols/configuration: global capacities `loongarch_num_bp_regs`/`loongarch_num_wp_regs`; control-word encoder `loongarch_point_encode_ctrl_reg`; insert/remove helpers; public APIs `loongarch_handle_breakpoint`, `loongarch_handle_watchpoint`, `loongarch_any_set_debug_regs_state`, `loongarch_region_ok_for_watchpoint`, `loongarch_stopped_data_address`.
- Dependencies/integration: relies on `loongarch_debug_reg_state` and Linux-specific notifier `loongarch_notify_debug_reg_change` from the companion header/implementation.
- Risks/study notes: control encoding is tightly coupled to LoongArch hardware semantics. Slot matching uses exact `(addr, ctrl)` identity plus refcounts, so inconsistent address canonicalization would duplicate entries.

## `sources/binutils-gdb/gdb/nat/loongarch-hw-point.h`
- Purpose: declares LoongArch hardware breakpoint/watchpoint limits, state structures, control macros, and helper APIs.
- Important symbols/configuration: max slot counts (`LOONGARCH_HBP_MAX_NUM`, `LOONGARCH_HWP_MAX_NUM`), `LOONGARCH_HWP_MAX_LEN_PER_REG`, `CTRL_PLV3_ENABLE`, `DR_CONTROL_ENABLED`, and `struct loongarch_debug_reg_state`.
- Dependencies/integration: consumed by both generic LoongArch watchpoint bookkeeping and Linux ptrace-backed update code.
- Risks/study notes: slot maxima are compile-time limits that must not exceed the bit width of the change bitmap type used by the Linux layer.

## `sources/binutils-gdb/gdb/nat/loongarch-linux-hw-point.c`
- Purpose: Linux-specific bridge from LoongArch debug-reg state to per-LWP pending-change bits and ptrace `GETREGSET`/`SETREGSET` operations.
- Important symbols/configuration: `loongarch_dr_change_callback`, `loongarch_notify_debug_reg_change`, `loongarch_linux_set_debug_regs`, `loongarch_linux_get_debug_reg_capacity`.
- Dependencies/integration: depends on `linux-nat.h` LWP iteration/arch-private hooks, LoongArch regset note types `NT_LOONGARCH_HW_WATCH` and `NT_LOONGARCH_HW_BREAK`, and `struct loongarch_user_watch_state`.
- Risks/study notes: actual hardware-register writes are deferred until resume time; this keeps ptrace traffic down but means per-LWP pending-change bits must stay synchronized. Capacity reads clamp to compile-time maxima and warn on unexpected kernel reports.

## `sources/binutils-gdb/gdb/nat/loongarch-linux-hw-point.h`
- Purpose: Linux/LoongArch declarations for debug-register regset layout, change-bit utilities, per-LWP arch-private state, and ptrace-backed helpers.
- Important symbols/configuration: `struct loongarch_user_watch_state`, `LOONGARCH_DEBUG_NUM_SLOTS`, `dr_changed_t`, `DR_MARK_*`/`DR_CLEAR_CHANGED`/`DR_HAS_CHANGED`, and `struct arch_lwp_info`.
- Dependencies/integration: shared by `loongarch-linux-hw-point.c` and `loongarch-linux.c`; requires the generic debug-state definitions from `nat/loongarch-hw-point.h`.
- Risks/study notes: change tracking is bitset-based; the headers explicitly assume the bit width can represent every hardware slot.

## `sources/binutils-gdb/gdb/nat/loongarch-linux.c`
- Purpose: per-thread lifecycle hooks for LoongArch Linux native debugging, mainly pushing deferred debug-register updates at resume time.
- Important symbols/configuration: `loongarch_linux_prepare_to_resume`, `loongarch_linux_new_thread`, `loongarch_linux_delete_thread`.
- Dependencies/integration: uses `arch_lwp_info` change bitmaps plus process-wide state from `loongarch_get_debug_reg_state`; writes hardware registers through `loongarch_linux_set_debug_regs`.
- Risks/study notes: new threads inherit process-wide hardware breakpoint/watchpoint state by marking all relevant slots changed. If arch-private state is missing, resume does nothing, which is correct only before any watchpoint state exists.

## `sources/binutils-gdb/gdb/nat/loongarch-linux.h`
- Purpose: public declarations for LoongArch Linux thread-resume/new-thread/delete-thread hooks.
- Important symbols/configuration: function declarations for `loongarch_linux_prepare_to_resume`, `loongarch_linux_new_thread`, `loongarch_linux_delete_thread`.
- Dependencies/integration: includes `gdb_proc_service.h` and is meant to be called by the Linux native target’s LWP management.
- Risks/study notes: this header is contract-only; correctness depends on callers invoking the hooks at the right lifecycle points.

## `sources/binutils-gdb/gdb/nat/mips-linux-watch.c`
- Purpose: MIPS Linux hardware watchpoint register manipulation, capability probing, and packing of GDB watchpoints into kernel watch registers.
- Important symbols/configuration: register accessors `mips_linux_watch_get_*`/`set_*`, lazy probe `mips_linux_read_watch_registers`, type mapping `mips_linux_watch_type_to_irw`, mask helper `fill_mask`, fitting algorithm `mips_linux_watch_try_one_watch`, and bulk writer `mips_linux_watch_populate_regs`.
- Dependencies/integration: depends on `PTRACE_GET_WATCH_REGS` data structures from the header and `enum target_hw_bp_type`.
- Risks/study notes: the packing logic is non-trivial; it first tries coverage by existing entries, then free slots, then multi-register splitting. Correct handling depends on kernel-reported style, valid-count, and mask bits.

## `sources/binutils-gdb/gdb/nat/mips-linux-watch.h`
- Purpose: declarations and fallback kernel-ABI structs/macros for MIPS hardware watch registers.
- Important symbols/configuration: optional definitions of `PTRACE_GET_WATCH_REGS`/`PTRACE_SET_WATCH_REGS`, `enum pt_watch_style`, `mips32_watch_regs`, `mips64_watch_regs`, `pt_watch_regs`, IRW bit macros, `struct mips_watchpoint`, and exported helper prototypes.
- Dependencies/integration: includes `<asm/ptrace.h>` and `break-common.h`; the `.c` file treats these structs as the ptrace ABI.
- Risks/study notes: structure alignment is forced to 8 bytes to match kernel expectations across compiler versions. Like the AArch64 sigcontext header, this file is ABI glue and highly sensitive to layout drift.
