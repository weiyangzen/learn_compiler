## `sources/bpf-next/kernel/kexec_core.c`
Purpose: core in-kernel kexec image lifecycle and execution path. It validates segment layouts, allocates/frees staging/control pages, loads segment data into source pages or crash destinations, exposes sysctl/sysfs state, and drives the final `kernel_kexec()` transition.

Important symbols/configuration:
- Global state: `__kexec_lock`, `kexec_in_progress`, `kexec_image`, `kexec_crash_image`, `kexec_load_disabled`, per-mode load limits.
- Segment validation: `sanity_check_segment_list()` enforces page alignment, non-overlap, `bufsz <= memsz`, total load <= half RAM, crash-kernel reservation checks under `CONFIG_CRASH_DUMP`, then `accept_memory()`.
- Allocation/loading: `do_kimage_alloc_init()`, `kimage_alloc_control_pages()`, `kimage_alloc_page()`, `kimage_load_segment()`, `kimage_map_segment()`, `kimage_free()`.
- Execution/control plane: `kernel_kexec()`, sysctls `kexec_load_disabled`, `kexec_load_limit_{panic,reboot}`, sysfs attrs `loaded`, `crash_loaded`, `crash_size`, crash CMA/hotplug attrs under config gates.

Dependencies:
- Uses arch hooks heavily: `machine_kexec*`, `arch_kexec_{post_alloc_pages,pre_free_pages}`, crash reservation helpers, `accept_memory()`.
- Integrates with PM/freezer/syscore/CPU hotplug in `kernel_kexec()`.
- File-based cleanup path delegates to `kimage_file_post_load_cleanup()`.

Integration role:
- Foundation beneath both traditional and file-based kexec loaders.
- Owns the descriptor chain (`IND_DESTINATION`, `IND_SOURCE`, `IND_INDIRECTION`, `IND_DONE`) consumed by machine-specific handoff code.

Risks:
- Address arithmetic is carefully checked but still subtle around `mem + memsz`/page rounding.
- `kimage_alloc_page()` is O(N^2) worst-case due to destination/source conflict resolution.
- Crash vs normal load paths differ materially; bugs can hide behind config gates.
- `kimage_load_cma_segment()` ends with `memset(ptr, 0, mbytes)` after loop, but `mbytes` is already zero there; zero-fill behavior relies on loop/page clearing elsewhere.

Study notes:
- Trace how `image->segment[]` becomes the linked entry list via `kimage_set_destination()` and `kimage_add_page()`.
- Compare normal-load copying with crash-load direct writes; this explains why crash kernels require reserved-memory validation.

## `sources/bpf-next/kernel/kexec_elf.c`
Purpose: ELF parser/validator used by `kexec_file_load` loaders to inspect an in-memory kernel image buffer and translate PT_LOAD program headers into kexec buffer placements.

Important symbols/configuration:
- Endianness/class conversion helpers: `elf{16,32,64}_to_cpu()`.
- Validation: `elf_read_ehdr()`, `elf_is_ehdr_sane()`, `elf_read_phdr()`, `elf_is_phdr_sane()`, `kexec_build_elf_info()`.
- Public entry points: `kexec_elf_probe()` and `kexec_elf_load()`.

Dependencies:
- Depends on `struct kexec_elf_info`, `struct kexec_buf`, `kexec_add_buffer()`, and arch `elf_check_arch()`.
- Uses kernel ELF structs only; no filesystem interaction here.

Integration role:
- Sits between a raw kernel image buffer and generic kexec segment placement.
- Converts ELF PT_LOAD segments into `kexec_add_buffer()` calls, preserving alignment, physical-address hints, and load order.

Risks:
- Only PT_LOAD segments are loaded; PT_INTERP explicitly rejects ordinary user executables.
- `lowest_load_addr` remains `ULONG_MAX` if there are no PT_LOAD segments; callers must already guarantee a valid executable image.
- Sanity checks focus on table bounds and overflow, not semantic validation beyond executable type/interpreter rejection.

Study notes:
- The parser supports cross-endian ELF by normalizing fields before use.
- `kexec_elf_probe()` is intentionally lightweight: validate, free, then ask `elf_check_arch()`.

## `sources/bpf-next/kernel/kexec_file.c`
Purpose: implements `kexec_file_load`, including kernel/initrd/cmdline ingestion, loader dispatch, signature/IMA handling, segment placement, purgatory digest setup, and image exchange into the global active slot.

Important symbols/configuration:
- Loader dispatch: `kexec_image_probe_default()`, `kexec_image_load_default()`, `kexec_image_post_load_cleanup_default()`.
- Temp-buffer cleanup: `kimage_file_post_load_cleanup()`.
- Signature path under `CONFIG_KEXEC_SIG`: `kexec_kernel_verify_pe_sig()`, `kimage_validate_signature()`, `sig_enforce`.
- Main setup/syscall: `kimage_file_prepare_segments()`, `kimage_file_alloc_init()`, `SYSCALL_DEFINE5(kexec_file_load, ...)`.
- Memory placement: `kexec_locate_mem_hole()`, `kexec_add_buffer()`, CMA fast path `kexec_alloc_contig()`.
- Purgatory integrity: `kexec_calculate_store_digests()`.
- Purgatory ELF relocation helpers under `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY`.

Dependencies:
- Reads files through `kernel_read_file_from_fd()`.
- Calls arch hooks for probing, relocation, excluded ranges, mem-hole selection, prepare/protect/unprotect.
- Integrates with IMA, KHO handover helpers, DMA CMA, ELF relocation logic, and purgatory symbols.

Integration role:
- High-level file-based entry path on top of `kexec_core.c`.
- Bridges architecture-specific image loaders with generic segment placement and final execution metadata.

Risks:
- Strong configuration branching: signature, IMA, purgatory, crash hotplug, handover, CMA.
- `kexec_add_buffer()` forbids adding segments after control pages exist; ordering bugs here are fatal.
- CMA allocation is opportunistic and must not overlap statically assigned regions; fallback logic matters.
- Purgatory relocation/symbol patching assumes valid embedded ELF metadata and architecture relocation support.

Study notes:
- Follow the syscall flow in order: permission/flags -> allocate/init -> `machine_kexec_prepare()` -> vmcoreinfo -> purgatory digests -> segment load -> `kexec_post_load()` -> global image swap.
- The purgatory code is a miniature ELF loader/relocator for a special in-kernel object, not a general module loader.

## `sources/bpf-next/kernel/kexec_internal.h`
Purpose: private glue header for kexec core/file code.

Important symbols/configuration:
- Declares internal helpers such as `do_kimage_alloc_init()`, `sanity_check_segment_list()`, `kimage_load_segment()`, `kimage_free()`.
- Defines the NMI-safe global lock API: `kexec_trylock()` / `kexec_unlock()` over `atomic_t __kexec_lock`.
- Under `CONFIG_KEXEC_FILE`, exposes `kimage_file_post_load_cleanup()`, `kexec_purgatory`, and `kexec_purgatory_size`.
- Under `CONFIG_KEXEC_HANDOVER`, declares `kho_locate_mem_hole()` and `kho_fill_kimage()`, otherwise supplies trivial inline stubs.

Dependencies:
- Includes only `<linux/kexec.h>` directly; expects broader type context from users.

Integration role:
- Centralizes private interfaces and config-dependent stubs so callers can compile without repeated `#ifdef`s.

Risks:
- Locking semantics matter: this is the serialization primitive for both normal and crash-image access, including NMI crash paths.
- Stubbed handover behavior defaults to success/no-op, so study callers with configs in mind.

Study notes:
- This file is useful as the minimal map of internal cross-file dependencies in the kexec subsystem.

## `sources/bpf-next/kernel/kheaders.c`
Purpose: exposes a compressed tarball of kernel headers through sysfs for tooling such as BPF/tracing build workflows.

Important symbols/configuration:
- Inline assembly emits `kernel_headers_data` / `kernel_headers_data_end` by `.incbin "kernel/kheaders_data.tar.xz"`.
- Sysfs binary attribute: `kheaders_attr` created as read-only `kheaders.tar.xz`.
- Module hooks: `ikheaders_init()` / `ikheaders_cleanup()`.

Dependencies:
- Relies on generated artifact `kernel/kheaders_data.tar.xz`.
- Publishes under global `kernel_kobj`.

Integration role:
- Simple distribution mechanism from build output into runtime sysfs.

Risks:
- Build/package dependency on the embedded tarball is implicit in the `.incbin`.
- No validation of embedded payload; sysfs file size is trusted from linker symbols.

Study notes:
- ABI surface is the sysfs filename and raw byte contents; tooling consuming it depends on that path and compression format.

## `sources/bpf-next/kernel/kprobes.c`
Purpose: full kprobes/kretprobes core: registration, aggregation of multiple probes at one address, optimized-jump probes, ftrace-backed probes, blacklist enforcement, module/init-text teardown, debugfs/sysctl exposure, and kretprobe instance management.

Important symbols/configuration:
- Global structures: `kprobe_table[]`, `kprobe_blacklist`, `kprobe_mutex`, per-CPU `kprobe_instance`.
- Probe lookup/lifecycle: `get_kprobe()`, `register_kprobe()`, `unregister_kprobe[s]()`, `enable_kprobe()`, `disable_kprobe()`, `kill_kprobe()`.
- Aggregation: `aggr_pre_handler()`, `aggr_post_handler()`, `init_aggr_kprobe()`, `register_aggr_kprobe()`.
- Optimization under `CONFIG_OPTPROBES`: instruction slot caches, optimizer thread/lists, `optimize_kprobe()`, `unoptimize_kprobe()`, `wait_for_kprobe_optimizer()`.
- Ftrace mode under `CONFIG_KPROBES_ON_FTRACE`: `arm_kprobe_ftrace()`, `disarm_kprobe_ftrace()`.
- Address safety/blacklisting: `_kprobe_addr()`, `check_kprobe_address_safe()`, `within_kprobe_blacklist()`.
- Kretprobes: `register_kretprobe[s]()`, `pre_handler_kretprobe()`, trampoline/rethook handlers, instance pool management.
- Init/debug integration: `init_kprobes()`, optional `init_optprobes()`, debugfs files `list`, `enabled`, `blacklist`.

Dependencies:
- Deeply tied to arch hooks (`arch_prepare_kprobe`, `arch_arm_kprobe`, relocation/optprobe helpers, blacklist helpers).
- Uses kallsyms, ftrace, modules, jump labels, static calls, perf ksymbol events, CPU hotplug, RCU/RCU Tasks, rethook or objpool depending on config.

Integration role:
- Central instrumentation substrate for dynamic breakpoint and return probes, shared by many tracing/debugging features.

Risks:
- Extremely concurrency-heavy: mixes mutexes, RCU, text patching, CPU hotplug exclusion, optimizer worker state.
- Behavior changes substantially by config (`OPTPROBES`, `KPROBES_ON_FTRACE`, `KRETPROBE_ON_RETHOOK`, modules, debugfs, sysctl).
- Address canonicalization and safety filtering are critical to avoid probing reserved/noinstr/init-freed text.
- Optimizer queues and delayed unoptimization/freeing are subtle; use-after-free avoidance depends on ordering and grace periods.

Study notes:
- Start with non-optimized register/unregister flow, then layer in aggregation, then optprobes.
- The “aggregator” concept is key: one hash-table entry can represent multiple logical probes at the same address.

## `sources/bpf-next/kernel/kstack_erase.c`
Purpose: STACKLEAK/KSTACK_ERASE support that poisons the used portion of a task’s kernel stack before returning to userspace, reducing disclosure of residual stack data.

Important symbols/configuration:
- Runtime disable path under `CONFIG_KSTACK_ERASE_RUNTIME_DISABLE`: static key `stack_erasing_bypass`, sysctl `kernel/stack_erasing`.
- Core erasure: `__stackleak_poison()`, `__stackleak_erase()`.
- Public entry points: `stackleak_erase()`, `stackleak_erase_on_task_stack()`, `stackleak_erase_off_task_stack()`.
- Stack-depth tracking hook: `__sanitizer_cov_stack_depth()` updates `current->lowest_stack`.

Dependencies:
- Uses `stackleak_task_{low,high}_bound()`, `stackleak_find_top_of_poison()`, `on_thread_stack()`, and task fields such as `lowest_stack`.
- Exports `__sanitizer_cov_stack_depth` for compiler/sanitizer instrumentation.

Integration role:
- Runtime mitigation called from entry/exit paths; the coverage hook tracks low-water stack usage during syscall/kernel execution.

Risks:
- Correctness depends on stack-context assumptions: on-task-stack path must not poison active frames.
- Runtime disabling uses static branching; callers must tolerate the fast no-op.
- `BUILD_BUG_ON` couples config values `CONFIG_KSTACK_ERASE_TRACK_MIN_SIZE` and `KSTACK_ERASE_SEARCH_DEPTH`.

Study notes:
- The distinction between erasing on the task stack and on a separate entry stack is central to safety.

## `sources/bpf-next/kernel/ksyms_common.c`
Purpose: tiny common helper split from kallsyms code to decide whether kernel symbol addresses may be shown to a given credential.

Important symbols/configuration:
- `kallsyms_for_perf()` allows relaxed visibility when `CONFIG_PERF_EVENTS` and `sysctl_perf_event_paranoid <= 1`.
- `kallsyms_show_value(const struct cred *cred)` implements `kptr_restrict` policy with `CAP_SYSLOG` checks via LSM hook `security_capable()`.

Dependencies:
- Depends on global `kptr_restrict`, perf sysctl, and security subsystem capability checks.

Integration role:
- Shared policy decision used by proc/debug output paths that may expose kernel addresses.

Risks:
- Security-sensitive behavior is compact but policy-dense; small changes affect address exposure broadly.
- `kptr_restrict` values fall through intentionally.

Study notes:
- This file is policy only; it does not perform symbol lookup itself.

## `sources/bpf-next/kernel/ksysfs.c`
Purpose: creates `/sys/kernel` and attaches miscellaneous kernel-wide sysfs attributes and a raw `.notes` binary export.

Important symbols/configuration:
- Global exported kobject: `kernel_kobj`.
- Read-only attrs: `uevent_seqnum`, `cpu_byteorder`, `address_bits`, `fscaps`, optional `vmcoreinfo`.
- Optional writable attrs: `uevent_helper`, `profiling`, `rcu_expedited`, `rcu_normal`.
- Binary attr: `notes` exposing `__start_notes..__stop_notes`.
- Init entry: `ksysfs_init()`.

Dependencies:
- Hooks into uevent state, profiling subsystem, vmcore info, file capability state, and RCU tuning globals.
- Other code, including `kheaders.c` and `kexec_core.c`, hangs additional sysfs content off `kernel_kobj`.

Integration role:
- Base container for unrelated kernel-global sysfs controls and metadata.

Risks:
- Writable knobs directly mutate global behavior; some rely on minimal validation (`kstrtoint`, string copy).
- Initialization failure tears down partially created sysfs state and logs one error path.

Study notes:
- `kernel_kobj` is a key integration point reused by many subsystems.

## `sources/bpf-next/kernel/kthread.c`
Purpose: kernel-thread infrastructure: creation via `kthreadd`, stop/park semantics, CPU binding and preferred affinity, worker-thread APIs, MM borrowing, and blkcg association.

Important symbols/configuration:
- Creation path: `__kthread_create_on_node()`, `kthread_create_on_node()`, `kthread_create_on_cpu()`, `kthreadd()`, `create_kthread()`.
- Per-thread metadata: `struct kthread`, `set_kthread_struct()`, `free_kthread_struct()`.
- Control flow: `kthread_should_stop()`, `kthread_should_park()`, `kthread_park()`, `kthread_unpark()`, `kthread_stop()`, `kthread_complete_and_exit()`.
- Affinity handling: `kthread_bind[_mask]()`, `kthread_affine_preferred()`, `kthreads_update_housekeeping()`, CPUHP callback `kthreads_online_cpu()`.
- Worker API: `kthread_worker_fn()`, `kthread_queue_work()`, delayed work/timer helpers, flush/cancel/destroy helpers, create-worker helpers.
- Address-space borrowing: `kthread_use_mm()` / `kthread_unuse_mm()`.
- Optional blkcg association under `CONFIG_BLK_CGROUP`.

Dependencies:
- Tied to scheduler, completion/waitqueue, CPU hotplug, cpusets/housekeeping, cgroups, mm switching, tracepoints, timers, freezer.

Integration role:
- Foundational generic API used across the kernel for long-lived service threads and serialized worker execution.

Risks:
- Many invariants rely on task inactivity before binding/affinity changes.
- Park/stop logic is subtle around wakeups, task state transitions, and completion ordering.
- Worker cancellation races with delayed timers are explicitly handled with `canceling` counters; misuse can still trigger warnings.
- `kthread_use_mm()` is membarrier/TLB sensitive and must be paired correctly.

Study notes:
- Separate the three layers mentally: raw kthreads, affinity/CPU-hotplug behavior, then `kthread_worker` as a higher-level queued-work abstraction.

## `sources/bpf-next/kernel/latencytop.c`
Purpose: records scheduler sleep latency causes for the LatencyTop userspace tool, both globally and per task, keyed by captured backtraces.

Important symbols/configuration:
- Global store: `latency_record[MAXLR]`, raw spinlock `latency_lock`, `latencytop_enabled`.
- Sysctl under `CONFIG_SYSCTL`: `kernel/latencytop`, which also forces schedstat on.
- Recording: `__account_scheduler_latency()`, helper `account_global_scheduler_latency()`.
- Reset helpers: `clear_tsk_latency_tracing()`, `clear_global_latency_tracing()`.
- Procfs export: `/proc/latency_stats` via `lstats_*` ops.

Dependencies:
- Uses stack trace capture `stack_trace_save_tsk()`, task-local latency arrays, procfs, seq_file, schedstat.

Integration role:
- Lightweight observability feature for sleep-induced latency attribution.

Risks:
- Fixed-size record arrays (`MAXLR`, `LT_SAVECOUNT`) silently stop tracking new causes when full.
- Global lock covers both global and per-task updates.
- Long interruptible waits (>5ms) are intentionally ignored, which shapes interpretation.

Study notes:
- Matching is by raw backtrace array equality, not symbolic text; `%ps` formatting is only for export.

## `sources/bpf-next/kernel/livepatch/Kconfig`
Purpose: Kconfig surface for kernel live patching and optional klp-build support.

Important symbols/configuration:
- `HAVE_LIVEPATCH`: arch capability flag.
- `LIVEPATCH`: user-visible feature, depends on dynamic ftrace-with-regs/args, modules, sysfs, `KALLSYMS_ALL`, `HAVE_LIVEPATCH`, and forbids `TRIM_UNUSED_KSYMS`.
- `HAVE_KLP_BUILD`: arch capability for klp-build.
- `KLP_BUILD`: auto-enabled when `LIVEPATCH && HAVE_KLP_BUILD`, selects `OBJTOOL`.

Dependencies:
- Livepatch is tightly coupled to ftrace-based redirection, module support, sysfs exposure, and full symbol retention.

Integration role:
- Governs whether the `kernel/livepatch` objects are built and whether build-time livepatch tooling support is enabled.

Risks:
- `!TRIM_UNUSED_KSYMS` is a hard constraint; symbol trimming would break runtime patch targeting.
- Architecture support is split between runtime livepatch ability and klp-build tooling support.

Study notes:
- This file defines only enablement policy; runtime behavior lives in the compiled livepatch objects.

## `sources/bpf-next/kernel/livepatch/Makefile`
Purpose: build rule for the livepatch subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_LIVEPATCH) += livepatch.o`
- `livepatch-objs := core.o patch.o shadow.o state.o transition.o`

Dependencies:
- Entire subsystem is compiled only when `CONFIG_LIVEPATCH=y`.
- The linked composite object consists of core patch registration, shadow vars, state tracking, and transition logic, as implied by filenames.

Integration role:
- Aggregates livepatch implementation units into one built object.

Risks:
- File list defines the subsystem composition boundary; missing/extra object changes ABI/runtime behavior.
- No config split per subcomponent here: all listed objects are coupled under `CONFIG_LIVEPATCH`.

Study notes:
- Use alongside `Kconfig` to understand the livepatch build graph: enablement is centralized and all runtime pieces are bundled together.
