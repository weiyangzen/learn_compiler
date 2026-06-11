## `sources/systemtap/remote.cxx`
Implements SystemTap remote execution backends: `direct`, `stapsh` variants (`direct_stapsh`, `unix_stapsh`, `libvirt_stapsh`, `ssh_remote`), and `ssh_legacy_remote`, with `uri_decoder` and the orchestration entrypoints `remote::create/run/run1/run2`. Key dependencies are `systemtap_session`, `make_run_command`, spawn/wait helpers, polling, and Unix socket/ssh/libvirt tooling; integration-wise this is the pass-5 execution bridge, including split unprivileged `prepare()` and privileged `start()` flows via temp arg files. Main risks are raw-pointer lifecycle/ownership, temp-file handoff races, shell/transport fragility in ssh fallback paths, static state in `stapsh::printout()` shared across instances, and many version-gated protocol assumptions (`stapsh` options, `-r` support, legacy single-remote tty behavior).

## `sources/systemtap/remote.h`
Defines the abstract `remote` interface with `prepare/start/finish`, optional poll hooks, factory `create`, and batch runners `run/run1/run2`. It depends on `session.h` and is the minimal execution contract used by `remote.cxx`; risk is mostly ownership/API sharpness because callers manage raw `remote*` and subclasses rely on virtual cleanup correctness.

## `sources/systemtap/rpm_finder.cxx`
Provides RPM database lookup for missing `-debuginfo` and `-devel` packages when `HAVE_LIBRPM` is enabled, centered on `missing_rpm_enlist`, `find_debug_rpms`, `find_devel_rpms`, and `missing_rpm_list_print`. It integrates with `systemtap_session` sets like `rpms_checked` and `rpms_to_install`, depends on librpm/NSS and executable discovery, and is used for user guidance rather than build/runtime execution. Risks are brittle RPM name rewriting based on `sourcerpm` string layout, non-thread-safe static init flags, and distro/package-manager assumptions (`dnf`/`yum`, debuginfo naming).

## `sources/systemtap/rpm_finder.h`
Declares the public RPM-finder helpers used elsewhere in the SystemTap frontend. It is a thin interface header with no guards shown; study note: the API is session-mutating and warning-oriented, not a pure query layer.

## `sources/systemtap/run-stap.in`
Shell wrapper that resolves source/build directories, exports `SYSTEMTAP_TAPSET`, `SYSTEMTAP_RUNTIME`, `SYSTEMTAP_STAPDYN`, `SYSTEMTAP_STAPRUN`, and execs built `stap` or `gdb --args` when `DEBUG_STAP` is set. It integrates development/build-tree execution and depends on Autoconf substitutions. Risk is mostly environment sensitivity and shell quoting simplicity.

## `sources/systemtap/runtest.sh`
Test harness wrapper that sets runtime/tapset env vars, optionally augments `LD_LIBRARY_PATH` for local elfutils, captures stdout/stderr/rc into `testresults`, and deletes logs on expected pass/fail conventions based on path matching `ok/`. It integrates repository tests with lightweight result retention. Risks are convention-heavy success logic, minimal quoting around some path derivations, and implicit dependence on test layout.

## `sources/systemtap/runtime/addr-map.c`
Dispatcher wrapper that includes the platform-specific `addr-map.c` implementation for kernel or dyninst runtime. Its purpose is build-time selection rather than logic; study note: actual address validation behavior lives entirely in backend-specific files.

## `sources/systemtap/runtime/addr-map.h`
Declares `lookup_bad_addr` and normalizes backend-specific types like `stp_mm_segment_t`, `VERIFY_READ`, and `VERIFY_WRITE`. It bridges translator/runtime code to backend address-safety checks; risk is ABI/config sensitivity around `set_fs` era differences and platform typedef selection.

## `sources/systemtap/runtime/alloc.c`
Backend selector for allocation helpers, including either `linux/alloc.c` or `dyninst/alloc.c`. Integration role is to present a common allocator surface to generated/runtime code.

## `sources/systemtap/runtime/arith.c`
Backend selector for arithmetic helpers. Actual semantics, especially division/modulo error behavior and RNG, come from backend implementations.

## `sources/systemtap/runtime/common_probe_context.h`
Template fragment for generated `struct context`, defining core probe execution state, optional fields by feature macros, register pointers, per-probe union state, unwind buffers, backtrace storage, and DWARF source caches. It is central integration glue between translator-generated handlers and runtime helpers; risk is very high layout sensitivity because comments already note manual initialization coupling in translator code and many conditional fields alter ABI/layout.

## `sources/systemtap/runtime/common_session_state.h`
Defines session-state constants and includes backend-specific session state extensions. It is part of generated common headers and coordinates high-level runtime lifecycle states.

## `sources/systemtap/runtime/compatdefs.h`
Kernel-only compatibility layer for compat-task detection, `task_pt_regs`, `_stp_current_pt_regs`, register-validity heuristics, and `get_kretprobe` fallback. It depends heavily on kernel config/arch feature probes and integrates low-level tapset/runtime access to task/register state. Risks are architecture churn and correctness gaps in heuristic `_stp_task_pt_regs_valid`.

## `sources/systemtap/runtime/copy.c`
Backend selector for user-copy helpers and includes `stp_string.c` first. Integration role is shared copy/string access abstraction.

## `sources/systemtap/runtime/debug.h`
Backend selector for debug macros/helpers. Current behavior depends entirely on per-backend implementation.

## `sources/systemtap/runtime/dyninst/addr-map.c`
Dyninst address-check stub: `lookup_bad_addr` always returns `0`, effectively allowing accesses. It satisfies the common API but does not enforce protection; major risk is that dyninst mode relies on other mechanisms for memory-safety and could mask bad-address bugs.

## `sources/systemtap/runtime/dyninst/alloc.c`
Maps common allocation APIs onto libc `malloc/calloc/free`, including fake percpu and NUMA helpers. It integrates dyninst runtime with userspace memory management; risks are semantic mismatch versus kernel allocators and the deliberate “uniprocessor/NUMA unaware” simplifications.

## `sources/systemtap/runtime/dyninst/arith.c`
Implements dyninst-side arithmetic helpers `_stp_div64`, `_stp_mod64`, `_stp_random_u_init`, `_stp_random_u`, `_stp_random_pm`. Dependencies are libc/time/random-device APIs; it mirrors kernel semantics for divide-by-zero error strings but uses a simple LCG RNG. Risks are weak randomness, non-thread-safe static seed initialization, and signed negation edge cases inherited from the kernel version.

## `sources/systemtap/runtime/dyninst/common_session_state.h`
Defines shared-memory-backed `stp_runtime_session`, accessors for atomic counters, globals, per-probe alibi/timing, contexts, and transport/session initialization in dyninst mode. It depends on shared memory, offptr, transport, session attributes, and translator-provided counts/types; integration-wise it is the core dyninst session ABI in shared memory. Risks are relocation sensitivity, heavy macro magic around offptr/global typing, and correctness dependence on `_stp_runtime_num_contexts` and allocation order.

## `sources/systemtap/runtime/dyninst/copy.c`
Implements self-process memory reads/writes via `process_vm_readv/writev` with `/proc/self/mem` fallback, plus string/user-copy helpers. It integrates generated dereference code with dyninst userspace targets; risks are kernel/glibc feature variability, `/proc/self/mem` write refusal on some systems, and partial-fault behavior around cross-page strings.

## `sources/systemtap/runtime/dyninst/debug.h`
Placeholder debug header with no current macros or helpers. Integration risk is that callers expecting richer debug infrastructure get nothing unless other files compensate.

## `sources/systemtap/runtime/dyninst/ilog2.h`
Provides a constant-expression `ilog2` macro copied from kernel style. It is compile-time utility code; risk is hard abort on invalid input and macro-only semantics.

## `sources/systemtap/runtime/dyninst/io.c`
Dyninst logging/error path built around `_stp_vlog`, `_stp_warn`, `_stp_error`, `_stp_softerror`, `_stp_dbug`, `_stp_exit`. It integrates with dyninst transport by sending warnings/errors as out-of-band data and debug through normal transport when possible. Risks include truncated logs, `_stp_error` not actually forcing exit here, and fallback-to-stderr behavior diverging from normal SystemTap transport semantics.

## `sources/systemtap/runtime/dyninst/linux_defs.h`
User-space reimplementations of many kernel macros/types/helpers: min/max/clamp, atomics, `do_div`, `strlcpy/strlcat`, `__get_user`/`__put_user`, and related annotations. It is foundational compatibility glue for sharing runtime code between kernel and dyninst backends. Risks are semantic drift from kernel behavior, macro side-effect pitfalls, and hidden dependence on `__copy_from_user/__copy_to_user` correctness.

## `sources/systemtap/runtime/dyninst/linux_hash.h`
Carries kernel-style multiplicative hash helpers `hash_32`, `hash_64`, `hash_long`, `hash_ptr`. Integration role is data-structure support for dyninst runtime code; low risk aside from platform word-size assumptions.

## `sources/systemtap/runtime/dyninst/linux_types.h`
Defines kernel-like primitive runtime types such as `cycles_t`, `atomic_t`, list heads, and page constants. It is basic ABI scaffolding for dyninst runtime structures.

## `sources/systemtap/runtime/dyninst/loc2c-runtime.h`
Dyninst-specific overrides for generated location/deref operations, register fetch/store, user memory access macros, and no-op access-begin/end wrappers. It integrates translator-generated probe code with dyninst runtime helpers; risk is high because incorrect macro behavior directly affects generated probe correctness and fault handling.

## `sources/systemtap/runtime/dyninst/map_list.h`
Aliases offset-based list implementations (`olist`/`ohlist`) into map-specific names. It exists to adapt shared-memory-safe list primitives to map code with no extra logic.

## `sources/systemtap/runtime/dyninst/map_runtime.h`
Implements dyninst map and per-context map allocation/initialization/deletion on shared memory (`_stp_map_new`, `_stp_pmap_new`, `_stp_map_init`, accessors). Dependencies are shared memory allocators, offptr, offset lists, and runtime context counts. Risks are one-big-allocation assumptions, empty `__stp_map_del`, and tight coupling to map node layout/translator-generated structures.

## `sources/systemtap/runtime/dyninst/namespaces.h`
Empty placeholder header. Study note: any namespace-related dyninst runtime adaptation is absent in this subset.

## `sources/systemtap/runtime/dyninst/offptr.h`
Defines relative-pointer abstraction `offptr_t` with multiple implementation modes, defaulting to shared-memory-global offsets, plus `DEFINE_OFFPTR_GETSET`. It is critical to dyninst shared-memory relocation safety and underpins lists, stats, globals, and session state. Risks are subtle pointer arithmetic/NULL conventions and strict dependence on `_stp_shm_base` stability until finalization.

## `sources/systemtap/runtime/dyninst/offset_list.h`
Implements doubly-linked and hlist variants using `offptr_t` instead of absolute pointers. This is core infrastructure for shared-memory-safe container structures; risks are the usual list-macro sharp edges plus dependence on correct offptr copying semantics.

## `sources/systemtap/runtime/dyninst/perf.c`
Empty file in this subset. Study note: perf-derived probe support likely exists elsewhere or is intentionally stubbed for dyninst here.

## `sources/systemtap/runtime/dyninst/print.c`
Dyninst print path built on transport reservation/flush, binary emission, and no-op locking stubs. It integrates formatted probe output with the shared-memory transport layer; risks include unsupported bulk mode, reliance on context-embedded print buffers, and silent failure if reservation returns null.

## `sources/systemtap/runtime/dyninst/probe_lock.h`
Implements probe lock acquisition/release using `pthread_rwlock_*`, with disabled trylock/skip-count logic behind `#if 0`. It bridges generated global-locking semantics into dyninst userspace. Main risk is blocking behavior differing from kernel trylock/time-limit expectations, which can change probe latency or deadlock characteristics.

## `sources/systemtap/runtime/dyninst/regs.c`
Architecture-specific register pretty-printers for dyninst `pt_regs` on x86, powerpc, and aarch64. It is diagnostic support used by runtime/debugging paths; coverage is architecture-limited and excludes some register classes by design.

## `sources/systemtap/runtime/dyninst/runtime.h`
Primary dyninst runtime umbrella header: pulls in platform shims, alloc/copy/io/shm/transport/stat/unwind/session pieces, shared pthread init helpers, ctor/dtor/session lifecycle, and exported bridge functions. It is the integration center for dyninst ABI/runtime behavior. Risks are high because initialization ordering, shared-memory finalization, constructor error deferral, and multi-process semantics are all encoded here.

## `sources/systemtap/runtime/dyninst/runtime_context.h`
Manages dyninst per-thread/per-context execution slots using shared-memory contexts plus thread-local `tls_context`, including allocation, acquisition, release, and stuck-context diagnostics. It integrates probe entry/exit with transport/stat per-context data. Risks are contention/stall behavior, limited fairness, and shutdown waiting that can only diagnose via stored `probe_index` because raw probe-point pointers are not cross-process safe.

## `sources/systemtap/runtime/dyninst/runtime_defines.h`
Sets compile-time dyninst runtime knobs like `_GNU_SOURCE`, `_FILE_OFFSET_BITS`, disabling overload logic, pagefault stubs, and a local `bool` definition. It is low-level portability/config plumbing; risk is namespace collisions from custom `bool`.

## `sources/systemtap/runtime/dyninst/session_attributes.c`
Implements dyninst session attribute defaults and setter parsing for internal `@`-prefixed fields like log level, PID, target, timezone, module, and outfile names. It integrates mutator-provided startup configuration into shared session state. Risks are string truncation/error handling semantics and global mutable init template state.

## `sources/systemtap/runtime/dyninst/session_attributes.h`
Declares `_stp_session_attributes` layout and the init/setter helpers. It is ABI-relevant because these fields are shared across processes through the dyninst session block.

## `sources/systemtap/runtime/dyninst/shm.c`
Implements dyninst shared memory creation, connection, growth via `mremap`, linear allocation, finalization, and teardown. It is fundamental infrastructure for all relocatable dyninst shared state. Main risks are allocation-order assumptions, relocation invalidating stale absolute pointers, no per-allocation free, and cleanup coordination across multiple processes.

## `sources/systemtap/runtime/dyninst/stapdyn.h`
Public dyninst ABI header exposing session lifecycle, probe metadata accessors, entry functions, shared-memory setup, global setter, and exit status APIs; also defines `STAPDYN_PROBE_FLAG_*` and an aarch64 `pt_regs` compatibility struct. It is binary-tooling relevant because stapdyn/mutators depend on these stable signatures. Risks are ABI drift sensitivity and cross-arch struct compatibility.

## `sources/systemtap/runtime/dyninst/stat_runtime.h`
Shared-memory-backed dyninst `Stat` allocation/access helpers, with per-context and aggregate storage via offptrs. It integrates statistical aggregations into the same relocation-safe memory model as maps/globals. Risks are dependence on `_stp_runtime_num_contexts`, single-allocation layout assumptions, and minimal locking (`STAT_LOCK/UNLOCK` no-ops here).

## `sources/systemtap/runtime/dyninst/sym.c`
Uses elfutils `Dwfl` to relocate a module offset by enumerating current-process modules and matching by name in `_stp_umodule_relocate`. It integrates symbol relocation for dyninst user modules. Risks are process-local assumptions (`getpid()` only), string-equality module matching, and error paths that call `_stp_error` without obvious early-return handling in this file.

## `sources/systemtap/runtime/dyninst/task_finder.c`
Empty file in this subset. Study note: task-finding support is either omitted for dyninst here or supplied elsewhere.

## `sources/systemtap/runtime/dyninst/timer.c`
Implements dyninst timer probe support using POSIX timers (`timer_create`, `timer_settime`, `SIGEV_THREAD`) with optional randomized intervals. It integrates timer-based probes in userspace. Risks are thread-based callback overhead, simplistic randomization, and dependence on external probe callback correctness.

## `sources/systemtap/runtime/dyninst/transport.c`
Large dyninst transport implementation: double-buffered session queue, per-context print/log buffers, consumer thread, OOB logging/system commands, duplicate-warning suppression, exit signaling, and buffer reservation/flush logic. It is the core runtime I/O path between probes and stapdyn/staprun-visible outputs. Risks are concurrency complexity, possible blocking/timeouts under backpressure, command execution via `sh -c`, memory-heavy per-context buffers, and correctness dependence on shared-memory/pthread coordination.

## `sources/systemtap/runtime/dyninst/transport.h`
Declares transport message types, buffer sizes, queue/session/context transport structures, and the transport API. It is ABI/layout critical because these structs live in shared memory and are consumed by transport logic.

## `sources/systemtap/runtime/dyninst/unwind.c`
Empty file in this subset. Study note: unwind support is referenced by `runtime.h` and context fields but implementation is not visible here.

## `sources/systemtap/runtime/dyninst/uprobes-regs.c`
Builds `pt_regs` snapshots from varargs for dyninst uprobes, with architecture-specific partial/full register loading before calling `enter_dyninst_uprobe`. It is binary-interface glue between Dyninst instrumentation callbacks and SystemTap probe entry. Risks are architecture-specific calling convention assumptions, static `regs` storage in partial mode, and the documented i386 workaround for Dyninst argument packing bugs.

## `sources/systemtap/runtime/dyninst/uprobes.c`
Implements exported dyninst probe/target metadata accessors over translator-generated `stapdu_targets` and `stapdu_probes`. It is read-only ABI glue for stapdyn mutators; risk is minimal beyond strict dependence on translator-generated tables and bounds checks returning sentinel `-1`.

## `sources/systemtap/runtime/dyninst/uprobes.h`
Defines dyninst uprobe metadata structs `stapdu_target` and `stapdu_probe`. It is binary-tooling relevant because stapdyn and generated code share this layout.

## `sources/systemtap/runtime/io.c`
Backend selector for runtime I/O implementation. In this subset it routes to dyninst or kernel backends.

## `sources/systemtap/runtime/k_syms.h`
Defines `KERNEL_RELOC_SYMBOL` by architecture/endian choice. It is a tiny configuration header affecting kernel symbol relocation logic elsewhere.

## `sources/systemtap/runtime/linux/access_process_vm.h`
Provides a local implementation of kernel `access_process_vm`-style helpers using `get_user_pages*`, `kmap`, and page copy helpers, with and without cache flushing. It integrates remote task memory access where kernels do not export the helper. Risks are extensive kernel-API signature churn, page-pin semantics, and architecture/cache correctness.

## `sources/systemtap/runtime/linux/addr-map.c`
Kernel backend for bad-address validation, with a fast path when `PR12970` is not enabled and a more elaborate blockmap implementation otherwise. Important symbols are `lookup_bad_addr[_user]`, `stp_access_ok`, `stp_nmi_uaccess_okay`, privilege checks, and optional map helpers like `add_bad_addr_entry`. It is central safety infrastructure for generated dereference operations; risks are privilege/context correctness, kernel API/version variability, and the unfinished blockmap maintenance path (`delete_bad_addr_entry` empty).

## `sources/systemtap/runtime/linux/alloc.c`
Kernel allocator layer with kmalloc/vmalloc/percpu/NUMA helpers, optional debug fencing/tracking, optional memory caps, and accounting. It integrates all runtime dynamic allocation in kernel mode. Risks are high because behavior changes materially under `DEBUG_MEM`, `STP_MAXMEMORY`, and sleeping/allocation-context conditions, and because leak/fence tracking itself can perturb runtime behavior.

## `sources/systemtap/runtime/linux/arith.c`
Kernel arithmetic backend implementing divide/modulo helpers, RNG, and large 64-bit divide support for several 32-bit architectures using copied libgcc-style routines and arch asm/macros. It is core generated-expression support in kernel runtime. Risks are complexity and architecture-specific maintenance burden, especially in the hand-rolled division code paths.

## `sources/systemtap/runtime/linux/autoconf-514-panic.c`
Compile probe checking availability/name of `panic_notifier_list`. It is build-configuration evidence only, used by autoconf-style feature detection.

## `sources/systemtap/runtime/linux/autoconf-access_ok_2args.c`
Compile probe detecting whether `access_ok` uses the 2-argument form. Integration role is generating compatibility macros for runtime address checks.

## `sources/systemtap/runtime/linux/autoconf-alloc-percpu-align.c`
Compile probe for `__alloc_percpu(sizeof, align)` support. It informs allocator compatibility code.

## `sources/systemtap/runtime/linux/autoconf-asm-access-ok.c`
Compile probe for `__access_ok(ptr, size)` availability. It feeds address-check compatibility selection.

## `sources/systemtap/runtime/linux/autoconf-asm-syscall.c`
Header-availability probe for `<asm/syscall.h>`. No logic beyond compile detection.

## `sources/systemtap/runtime/linux/autoconf-asm-tlbflush-h.c`
Header-availability probe for `<asm/tlbflush.h>`. It supports conditional inclusion elsewhere.

## `sources/systemtap/runtime/linux/autoconf-atomic_fetch_add_unless.c`
Compile probe for `atomic_fetch_add_unless`. It is used to configure compatibility around atomic APIs.

## `sources/systemtap/runtime/linux/autoconf-bio-bi_opf.c`
Compile probe checking for `struct bio::bi_opf`, documenting the kernel rename from `bi_rw`. It is a build compatibility detector tied to block-layer API churn.

## `sources/systemtap/runtime/linux/autoconf-blk-types.c`
Compile probe ensuring `<linux/blk_types.h>` is usable, including a RHEL-specific comment about indirect header needs. It informs block-layer compatibility.

## `sources/systemtap/runtime/linux/autoconf-compat-utimbuf.c`
Compile probe for `struct compat_utimbuf`. It is a CONFIG/ABI feature check.

## `sources/systemtap/runtime/linux/autoconf-compat_sigaction.c`
Compile probe for `struct compat_sigaction` gated on `CONFIG_COMPAT`. It is compatibility detection for signal-related runtime code.

## `sources/systemtap/runtime/linux/autoconf-constant-tsc.c`
Compile probe for `X86_FEATURE_CONSTANT_TSC`. It is CPU-feature compatibility detection.

## `sources/systemtap/runtime/linux/autoconf-cpu-clock.c`
Compile probe for `cpu_clock()` visibility/usability, with comments about inlining/export churn. It feeds timing-related compatibility logic.

## `sources/systemtap/runtime/linux/autoconf-d-real-inode.c`
Compile probe for `d_real_inode()`. It supports filesystem API compatibility across kernel versions.

## `sources/systemtap/runtime/linux/autoconf-dpath-path.c`
Compile probe for `d_path(struct path*, ...)` usage. It is another filesystem API feature detector.

## `sources/systemtap/runtime/linux/autoconf-files_lookup_fd_raw.c`
Compile probe for `files_lookup_fd_raw`. It informs fd/file lookup compatibility.

## `sources/systemtap/runtime/linux/autoconf-from_kuid_munged.c`
Compile probe for `from_kuid_munged()`. It supports UID namespace compatibility.

## `sources/systemtap/runtime/linux/autoconf-fs_supers-hlist.c`
Compile probe checking whether `super_block::s_instances` uses hlist semantics. It detects VFS data-structure evolution for compatibility code.

## `sources/systemtap/runtime/linux/autoconf-generated-compile.c`
Compile probe for `<generated/compile.h>` and `UTS_VERSION`. It feeds build metadata compatibility.

## `sources/systemtap/runtime/linux/autoconf-genhd.c`
Compile probe ensuring `<linux/genhd.h>` exists even on backported kernels where version checks are insufficient. It is block-device header compatibility plumbing.

## `sources/systemtap/runtime/linux/autoconf-get-kretprobe.c`
Compile probe for `get_kretprobe()`. It informs use of direct API versus compatibility shim.

## `sources/systemtap/runtime/linux/autoconf-get_user_page_vma_remote.c`
Compile probe for `get_user_page_vma_remote()` and the newer `get_user_pages_remote()` API shape. It directly supports the compatibility matrix used in `access_process_vm.h`.
