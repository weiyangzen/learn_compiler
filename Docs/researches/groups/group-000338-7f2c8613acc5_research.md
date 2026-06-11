## `sources/binutils-gdb/gdb/printcmd.c`
- Purpose: implements most CLI value-printing/examination behavior in GDB: `print`, `call`, `output`, `set`, `x`, `display`, `printf`, `eval`, `info address`, `info symbol`, plus memory-tag subcommands.
- Important state: `last_format`, `last_size`, `last_count`, `last_print_tags`, `next_type`, `next_address`, `last_examine_value`, `all_displays`, and tunables `max_symbolic_offset` / `print_symbol_filename`. These persist command defaults and auto-display state across CLI interactions.
- Core parsing/formatting path: `decode_format` parses `/FMT`; `format_to_type` maps format+size to builtin types; `print_formatted` dispatches between typed `value_print` and raw scalar formatting; `print_scalar_formatted` is the low-level formatter for integers/floats/chars/addresses with endian, width, fixed-point, biased-range, and pointer-width handling.
- Address/symbol integration: `print_address_symbolic`, `build_address_symbolic`, `print_address`, `print_address_demangle`, and `set_next_address` connect printing to symbol tables, minimal symbols, overlays, demangling, and convenience variables `$_` / `$__`.
- Memory examination path: `x_command` drives `do_examine_next_address`, which supports forward/backward scans, instruction disassembly, string backtracking, lazy memory fetch via `value_at_lazy`, branch-delay-slot handling, and optional memory-tag range output through `gdbarch_*memtag*` hooks.
- Auto-display path: `display` objects store parsed expression, source string, block/program-space scope, enable bit, and format; `do_one_display` reparses when architecture/objfile context changes and `clear_dangling_display_expressions` invalidates cached expressions on objfile unload.
- Dependencies: heavy coupling to expression parsing/evaluation, value printing, symtabs/objfiles/overlays, CLI option processing, disassembly, charset conversion, memory-tag target hooks, UI styling/output, and inferior/frame selection.
- Risks/study notes: this file mixes command registration, parsing, target memory access, symbol lookup, and UI concerns in one large unit. Watch stateful defaults, architecture-sensitive reparsing, partial/lazy value fetches, backward string/instruction heuristics, and the many places where convenience variables or `next_address` are mutated as side effects.

## `sources/binutils-gdb/gdb/probe.c`
- Purpose: generic frontend for static probes in GDB. It parses probe linespecs, finds probes across objfiles/program spaces, powers `info probes`, `enable/disable probes`, ignore filters, and `_probe_arg*` convenience variables.
- Key abstraction: `any_static_probe_ops` is the catch-all backend for generic `-p` / `-probe` linespecs. Real probe backends register themselves in `all_static_probe_ops` and implement `static_probe_ops`.
- Lookup flow: `parse_probes` splits `objfile:provider:name`, resolves matching probes via `parse_probes_in_pspace`, and returns `symtab_and_line` records with explicit PC, section, program space, probe pointer, and objfile.
- Listing/filtering: `collect_probes` applies regex filters over objfile/provider/name; `compare_probes` sorts by provider, name, address, then objfile; `info_probes_for_spops` builds a `ui_out` table with backend-specific extra columns supplied by `gen_info_probes_table_header` / `gen_info_probes_table_values`.
- Runtime integration: `find_probe_by_pc` maps current PC to a bound probe; `probe_safe_evaluate_at_pc` and `compute_probe_arg`/`compile_probe_arg` expose probe arguments to CLI and agent expressions via `_probe_argc` and `_probe_arg0`..`_probe_arg11`.
- Administrative controls: `enable_probes_command` / `disable_probes_command` call backend `enable`/`disable` only if `can_enable()` is true. `maintenance ignore-probes` maintains double-buffered compiled regex filters and optional verbose logging through `ignore_probe_p`.
- Dependencies: objfile symbol readers (`sym_probe_fns`), linespec/location parsing, regex support, frame/arch access, value evaluation, agent expression compilation, and `ui_out`.
- Risks/study notes: probe matching is linear over objfiles and probes; correctness depends on backend-supplied strings and column counts matching exactly. The ignore filter is global mutable state. `find_probe_by_pc` currently does exact relocated-address matching only.

## `sources/binutils-gdb/gdb/probe.h`
- Purpose: declares the backend/frontend contract for static probes.
- Main types: `static_probe_ops` defines backend-wide operations (`is_linespec`, `get_probes`, `type_name`, optional `can_enable`, extra info columns). `probe` defines per-probe behavior such as relocation, argument counting/evaluation, agent-expression compilation, semaphore hooks, enable/disable, and extra table values.
- Data model: a probe stores generic metadata only: name, provider, unrelocated text-relative address, and architecture. Relocation is deferred through `get_relocated_address(objfile)`.
- Binding model: `bound_probe` pairs a `probe*` with its defining `objfile*`, because probes themselves are program-space independent while actual use requires relocation context.
- Public integration points: linespec decoding (`probe_linespec_to_static_ops`, `parse_probes`), PC lookup (`find_probe_by_pc`), objfile scanning (`find_probes_in_objfile`), `info probes` support, `_probe_arg*` helpers, and ignore-filter query `ignore_probe_p`.
- Dependencies: symtab/linespec/frame/value/agent-expression code are all implied by the API surface.
- Risks/study notes: backend authors must keep `gen_info_probes_table_header` and `gen_info_probes_table_values` aligned in count/order, and must ensure probe objects remain valid as long as objfile-owned probe vectors are exposed.

## `sources/binutils-gdb/gdb/proc-api.c`
- Purpose: tracing/debugging layer for Solaris `/proc` API interactions, mainly pretty-printing control writes and syscall wrappers used when `PROCFS_TRACE` is enabled.
- Important state/config: `procfs_trace`, `procfs_file`, and `procfs_filename` control whether traces are emitted and where. `prepare_to_trace` lazily opens the output file. CLI registration adds `set/show procfs-trace` and `set/show procfs-file`.
- Core wrappers: `write_with_trace`, `lseek_with_trace`, `open_with_trace`, `close_with_trace`, `wait_with_trace`, and `procfs_note`. They log operations, then call the real libc/syscall functions.
- Decode tables: `rw_table` maps `/proc` control opcodes like `PCSET`, `PCSFAULT`, `PCRUN`, etc. to symbolic names/descriptions. `write_with_trace` special-cases structured payloads and uses helpers from `proc-utils.h` to pretty-print signal/fault/syscall sets.
- Integration role: `proc-utils.h` conditionally macro-redefines `write`, `lseek`, `ioctl`, `open`, `close`, `wait` to these wrappers under `PROCFS_TRACE`, so other `/proc` code can be instrumented without invasive call-site changes.
- Dependencies: Solaris `/proc` headers, `info_verbose`, pretty-printers from `proc-events.c` / `proc-flags.c` / `proc-why.c`, and standard file descriptors/syscalls.
- Risks/study notes: tracing is global and file-backed, not thread-safe, and assumes Solaris control-word layouts. `ioctl_with_trace` is declared in the header but not defined in this snippet, so its implementation lives elsewhere. Logging paths mix stdout and file output based on configuration.

## `sources/binutils-gdb/gdb/proc-events.c`
- Purpose: pretty-printers for Solaris `/proc` event sets: syscalls, signals, and hardware faults.
- Syscall support: `init_syscall_table` fills a static `syscall_table[MAX_SYSCALLS]` using many `#ifdef SYS_*` entries; printers map syscall numbers or `sysset_t` membership to symbolic names.
- Signal support: `signal_table` maps standard and Solaris-specific signals to names/descriptions; `proc_prettyfprint_signalset` iterates `0..NSIG` and prints each member.
- Fault support: `fault_table` maps `FLT*` values; `proc_prettyfprint_faultset` iterates the table rather than numeric ranges, avoiding dependence on contiguous fault numbers.
- Integration role: these helpers are consumed by `/proc` tracing/status code, especially `proc-api.c` and `proc-why.c`.
- Dependencies: Solaris headers `sys/procfs.h`, `sys/syscall.h`, `sys/fault.h`, plus the shared declarations in `proc-utils.h`.
- Risks/study notes: syscall table correctness depends on initialization in `INIT_GDB_FILE(proc_events)` before use. `MAX_SYSCALLS` is fixed and “pretty arbitrary”; out-of-range syscall numbers would index unsafely in `proc_prettyfprint_syscall`. Signal comments note alias sensitivity.

## `sources/binutils-gdb/gdb/proc-flags.c`
- Purpose: pretty-printer for `prstatus.pr_flags`/`lwpstatus` flag bits in Solaris `/proc`.
- Important symbols: `pr_flag_table` maps `PR_STOPPED`, `PR_ISTOP`, `PR_STEP`, `PR_ASYNC`, `PR_PTRACE`, etc. to names and descriptions; `proc_prettyfprint_flags` emits all matching flag names and optional verbose descriptions.
- Integration role: used by status tracing helpers such as `proc_prettyfprint_status` in `proc-api.c`.
- Dependencies: only Solaris `sys/procfs.h` and shared declarations from `proc-utils.h`.
- Risks/study notes: the table is simple but fully manual; correctness depends on platform header constants. One entry looks suspicious: `PR_MSFORK` is labeled `"PR_PCOMPAT"` in the visible code, which may be a naming/description typo worth checking.

## `sources/binutils-gdb/gdb/proc-service.c`
- Purpose: implements the `proc_service.h` API GDB exposes to thread-debugging libraries such as `libthread_db`.
- Address conversion helpers: `ps_addr_to_core_addr` and `core_addr_to_ps_addr` preserve sign extension according to `exec_bfd()`’s VMA policy, which matters when translating between GDB `CORE_ADDR` and `psaddr_t`.
- Memory/register service functions: `ps_pdread`/`ps_pdwrite` delegate to `ps_xfer_memory` with scoped inferior switching; `ps_lgetregs`/`ps_lsetregs` and FP variants bridge between target regcache and `prgregset_t`/`prfpregset_t` using `fill_*`/`supply_*` helpers.
- Symbol lookup: `ps_pglobal_lookup` ignores `OBJ` and simply does a minimal-symbol lookup in the inferior’s program space, returning `PS_NOSYM` on failure.
- Architecture integration: `get_ps_regcache` deliberately uses the inferior’s main architecture rather than per-thread architecture because `libthread_db` expects that register layout.
- Dependencies: inferior/thread/program-space management, target memory/register APIs, BFD VMA policy, regcache/gregset/fpregset conversion helpers, and the `gdb_proc_service.h` ABI.
- Risks/study notes: symbol lookup is intentionally approximate (`OBJ` ignored). Address-sign-extension behavior is subtle and ABI-sensitive. Register transfer correctness depends on the “main architecture” assumption holding for the target/thread-db combination.

## `sources/binutils-gdb/gdb/proc-utils.h`
- Purpose: shared declarations/macros for Solaris/SVR4 `/proc` support and tracing.
- Content: declares all pretty-printers from `proc-why.c`, `proc-events.c`, `proc-flags.c`; tracing wrappers from `proc-api.c`; `PROCFS_NOTE`/`PROC_PRETTYFPRINT_STATUS` helper macros; and `procfs_ctl_t` as the control-word width for `/proc/PID/ctl`.
- Key configuration: under `PROCFS_TRACE`, macro interposition rewrites `write`, `lseek`, `ioctl`, `open`, `close`, and `wait` to tracing wrappers that capture file/line metadata.
- Integration role: central header that lets multiple `/proc` source files share formatting helpers and optionally enable trace instrumentation with minimal source changes.
- Risks/study notes: macro replacement of libc/syscall names is invasive and can surprise readers or tooling; it depends on inclusion order and only activates when `PROCFS_TRACE` is defined.

## `sources/binutils-gdb/gdb/proc-why.c`
- Purpose: pretty-printer for `/proc` stop reasons (`pr_why`) and associated payload (`pr_what`) from `prstatus`/`lwpstatus`.
- Important symbols: `pr_why_table` covers `PR_REQUESTED`, `PR_SIGNALLED`, `PR_SYSENTRY`, `PR_SYSEXIT`, `PR_JOBCONTROL`, `PR_FAULTED`, `PR_SUSPENDED`, `PR_CHECKPOINT`.
- Core behavior: `proc_prettyfprint_why` prints the symbolic reason and, for signal/fault/syscall cases, delegates to the corresponding printers in `proc-utils.h` using `what` as the signal number, fault number, or syscall number.
- Integration role: called from `/proc` status tracing, especially `proc_prettyfprint_status`.
- Dependencies: Solaris `sys/procfs.h` and the event-formatting helpers.
- Risks/study notes: unknown `why` values fall back to generic output. Formatting includes embedded newline behavior and per-case text like “Entry to” / “Exit from”, so callers should not assume line-free fragments.

## `sources/binutils-gdb/gdb/process-stratum-target.c`
- Purpose: default implementation for process-stratum targets, i.e. targets that manage live process execution.
- Core defaults: `thread_architecture` resolves through the owning inferior; `has_all_memory`, `has_memory`, `has_stack`, `has_registers` all require a selected inferior/thread; `has_execution` requires a live `pid`.
- Inferior lifecycle integration: `follow_exec` and `follow_fork` push process targets onto new inferiors and seed initial threads when execution migrates or forks.
- Event bookkeeping: `maybe_add_resumed_with_pending_wait_status`, `maybe_remove_resumed_with_pending_wait_status`, and `random_resumed_with_pending_wait_status` maintain and query an intrusive list of threads that are both resumed and already hold a pending waitstatus, optimizing hot-path event selection.
- Utility helpers: `find_thread` searches within the owning inferior; `all_non_exited_process_targets` deduplicates active process targets across inferiors; `switch_to_target_no_thread` switches program space/inferior context without choosing a thread.
- Dependencies: inferior/thread registries, target stack manipulation, waitstatus/thread internal state, intrusive thread lists, and debug logging via `infrun_debug_printf`.
- Risks/study notes: correctness relies on callers keeping the pending-wait-status list synchronized with thread state transitions. `random_resumed_with_pending_wait_status` uses `rand()`, so ordering is intentionally nondeterministic.

## `sources/binutils-gdb/gdb/process-stratum-target.h`
- Purpose: declares the abstract base class for all process-stratum targets.
- Key API: fixes `stratum()` to `process_stratum`, provides overridable `connection_string`, async/non-stop/randomization capability defaults, per-thread architecture lookup, follow-exec/fork hooks, shareability contract, thread lookup, and pending-wait-status bookkeeping.
- Important state: public `threads_executing`, `connection_number`, and `commit_resumed_state`; private `m_resumed_with_pending_wait_status` intrusive list caches resumed threads with pending events.
- Behavioral contract: comments around `commit_resumed_state` define a batching model where targets may defer actual resumption until `commit_resumed`, and guarantee that `resume`, `stop`, and `wait` are called with the flag false.
- Helper APIs: `as_process_stratum_target` checked downcast, `all_non_exited_process_targets`, and `switch_to_target_no_thread`.
- Dependencies: `target_ops`, inferior/thread abstractions, checked static cast utilities, unordered sets, and thread list node types.
- Risks/study notes: subclasses inherit non-shareable behavior by default and must opt in explicitly. The correctness of the resumed-thread cache and `commit_resumed_state` protocol is central to process-target implementations layered on this base.
