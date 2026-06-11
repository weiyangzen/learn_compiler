## `sources/binutils-gdb/gdbserver/thread-db.cc`
Purpose: Linux `gdbserver` integration with `libthread_db` for user-thread discovery, thread handles, TLS lookup, and cleanup around inferior processes using pthread/NPTL.

Important symbols/configuration:
- `struct thread_db` holds per-process `ps_prochandle`, `td_thragent_t *`, symbol lookup state, optional `dlopen` handle, and resolved `libthread_db` entry points.
- `thread_db_init`, `thread_db_detach`, `thread_db_mourn` are the lifecycle entry points.
- `find_one_thread`, `thread_db_find_new_threads`, `thread_db_notice_clone` populate/refresh `lwp_info` with `td_thrhandle_t` and `ti_tid`.
- `thread_db_get_tls_address` handles both normal TLS lookup (`td_thr_tls_get_addr`) and the static `-pthread` fallback (`td_thr_tlsbase` with module id `1`).
- Build-time split: `USE_LIBTHREAD_DB_DIRECTLY` uses direct linkage; otherwise it loads symbols with `dlopen`/`dlsym` and searches `LIBTHREAD_DB_SEARCH_PATH`.

Dependencies:
- Linux process/thread abstractions from `linux-low.h`, `nat/linux-procfs.h`, `gdb_proc_service.h`, `nat/gdb_thread_db.h`.
- Symbol lookup path via `look_up_one_symbol` and client-driven symbol cache timing.
- Current-thread/process switching via `scoped_restore_current_thread`, `switch_to_process`, `switch_to_thread`.

Integration role:
- Bridges kernel LWPs already known to `gdbserver` with libc thread metadata needed for TLS and thread handles.
- Uses `/proc/PID/task` when available to avoid risky `td_ta_thr_iter`; falls back to libthread_db iteration otherwise.
- Exposes monitor command `set libthread-db-search-path`.

Risks:
- Heavy dependence on inferior memory consistency; stale pthread structures can make iteration fail and trigger retries.
- TLS path assumes target addresses fit in host `psaddr_t`; comment explicitly says 32-bit debugger cannot inspect 64-bit TLS this way.
- Search-path handling intentionally ignores `$pdir`, so colocated inferior `libpthread` discovery is incomplete here.
- `find_one_thread`/clone handling depends on temporarily switching current inferior context correctly.

Study notes:
- Read this together with `gdb_proc_service` hooks: that is where libthread_db reads inferior memory/registers.
- The symbol prefetch model is important: after `thread_db_look_up_symbols`, cache misses are treated as real absence, not “ask GDB later”.

## `sources/binutils-gdb/gdbserver/tracepoint.cc`
Purpose: shared implementation for both `gdbserver` and the in-process tracing agent (IPA) supporting trap tracepoints, fast/jump tracepoints, trace-state variables, trace buffers, remote protocol commands, and fast-trace synchronization.

Important symbols/configuration:
- Dual-mode build controlled by `IN_PROCESS_AGENT`; the same source emits host-side server logic and inferior-side agent logic.
- Core data types:
  - `tracepoint`, with per-location semantics, actions, condition, counts, fast-trace metadata, and host-only installation state.
  - `tracepoint_action` plus `collect_memory_action`, `collect_registers_action`, `eval_expr_action`.
  - `traceframe` packed header plus variable block payloads tagged `'R'`, `'M'`, `'V'`, `'S'`.
  - `trace_state_variable`.
  - `trace_buffer_control` / `ipa_trace_buffer_control` for circular-buffer state.
- Exported IPA ABI globals/functions include `tracepoints`, `tracing`, `collecting`, `trace_buffer_ctrl_curr`, `gdb_collect`, `stop_tracing`, `flush_trace_buffer`, `cmd_buf`, helper function pointers, and heap/jump/trampoline buffers.
- Remote-protocol handlers: `QTinit`, `QTDP`, `QTDV`, `QTStart`, `QTStop`, `QTFrame`, `QTBuffer:*`, `qTStatus`, `qTfP`, `qTsP`, `qTV`, etc.

Dependencies:
- Agent-expression parsing/evaluation/compilation via `ax.h`, `gdb_parse_agent_expr`, `gdb_eval_agent_expr`, target bytecode emitters.
- Breakpoint and target memory APIs: `set_breakpoint_at`, `target_write_memory`, `read_inferior_memory`, fast-trace jump helpers.
- Register/tdesc machinery via `tdesc.h`, `regcache`, `supply_regblock`, IPA target descriptions.
- Host/inferior communication via `agent_run_command` and a helper thread/socket inside the IPA.

Integration role:
- On the server side, manages tracepoint definitions sent over RSP, installs trap or fast tracepoints, owns the user-visible trace buffer, and serves traceframe queries.
- On the IPA side, executes `gdb_collect` in the inferior on fast-trace hits, evaluates conditions/actions with minimal allocation, and publishes buffers/symbols for host control.
- Synchronizes server and IPA trace buffers with a transaction/token scheme around `trace_buffer_ctrl_curr`; GDBserver “wins” concurrent updates and can flush IPA data safely.

Risks:
- Concurrency is the dominant complexity: IPA and server both mutate shared inferior memory, with correctness depending on token bits, barriers, breakpoints at `about_to_request_buffer_space`, and restart loops.
- Fast tracepoint installation/reuse at identical addresses relies on linked-list order and shared jump-pad state; incorrect ordering can make later tracepoints unreachable.
- Traceframe parsing uses compact ad hoc block formats and wraparound logic; malformed sizes or mismatched target descriptions would corrupt interpretation.
- `get_timestamp` uses `steady_clock` but comments describe Unix epoch microseconds; visible code returns monotonic time since unspecified epoch, so semantics and comment differ.
- Many host-side writes assume inferior ABI/layout compatibility for exported structs and pointers.

Study notes:
- Read by subsystem:
  1. data model and trace buffer allocator,
  2. RSP command handlers,
  3. fast-trace install/download/upload path,
  4. IPA helper thread / command path.
- The IPA ABI is source-level, not a formal schema; exported variable names and struct layouts are effectively binary contracts.
- `collect_data_at_tracepoint`, `do_action_at_tracepoint`, and `condition_true_at_tracepoint` are the core execution path for both trap and fast modes.

## `sources/binutils-gdb/gdbserver/tracepoint.h`
Purpose: public interface and ABI-control macros for tracepoint support shared between `gdbserver` and the in-process agent build.

Important symbols/configuration:
- Export control macros:
  - `IP_AGENT_EXPORT_FUNC`
  - `IP_AGENT_EXPORT_VAR`
  - `IP_AGENT_EXPORT_VAR_DECL`
- `IPA_BUFSIZ` fixes the small diagnostic buffer size used for trampoline/setup errors.
- Declares global control points such as `tracing`, `disconnected_tracing`, `stop_tracing`, query/set handlers, traceframe readers, fast-trace collection inspection, and agent helper accessors (`get_raw_reg_func_addr`, TSV getter/setter function addresses).
- Defines `fast_tpoint_collect_status` and `enum class fast_tpoint_collect_result`.

Dependencies:
- Requires shared types like `thread_info`, `CORE_ADDR`, `ULONGEST`, `regcache`, `target_desc`, `eval_agent_expr_context`.
- `IN_PROCESS_AGENT` branch declares low-level IPA hooks such as `initialize_low_tracepoint`, register suppliers, trampoline/jump-pad allocation.

Integration role:
- Separates host-only and IPA-only APIs at compile time while preserving a common source base.
- Encodes which IPA symbols must remain exported and C-linkage stable for host lookup.

Risks:
- This header is part of the implicit host/IPA ABI; changing export macros, symbol names, or function signatures can break runtime symbol lookup.
- Duplicate `stop_tracing` declaration appears in both common and non-IPA sections; harmless but worth noting during refactors.

Study notes:
- Use this as the map for what `tracepoint.cc` intentionally exposes across the host/inferior boundary.
- The comments around exported variables explain why definitions often use separate `extern "C"` blocks.

## `sources/binutils-gdb/gdbserver/utils.cc`
Purpose: small shared utility implementation for error reporting, OOM handling, internal diagnostics, and address formatting across `gdbserver` and IPA builds.

Important symbols/configuration:
- `PREFIX`/`TOOLNAME` switch output strings based on `IN_PROCESS_AGENT`.
- `abort_or_exit` uses `DEVELOPMENT` to choose `abort()` vs `exit(1)`.
- `malloc_failure`, `verror`, `vwarning`, `internal_verror`, `internal_vwarning`.
- `paddress` delegates to `phex_nz`.
- Host-only `vformat_exception` converts exceptions to `std::string`.

Dependencies:
- Shared exception layer on non-IPA builds via `throw_verror`/`GENERIC_ERROR`.
- Printing utilities like `phex_nz`, `string_vprintf`.

Integration role:
- Centralizes the divergent fatal-error behavior between standalone server and in-process agent.
- `paddress` is used widely in tracepoint/debug logging to render `CORE_ADDR`.

Risks:
- IPA `verror` exits immediately instead of unwinding via exceptions, so callers shared with host mode must tolerate drastically different failure behavior.
- Release-mode fatal paths intentionally avoid core dumps, which can reduce diagnosability on deployed targets.

Study notes:
- This file is tiny but semantically important because many subsystems rely on `error`/`warning` behavior differences between host and IPA modes.

## `sources/binutils-gdb/gdbserver/utils.h`
Purpose: minimal declaration surface for utility helpers currently exposing only address formatting.

Important symbols/configuration:
- Declares `const char *paddress (CORE_ADDR addr);`.

Dependencies:
- Assumes `CORE_ADDR` is already available from included upstream headers.

Integration role:
- Lightweight shared include for modules that want formatted addresses without dragging in the `.cc` implementation details.

Risks:
- Very narrow header; implicit dependency on prior definition of `CORE_ADDR` means include ordering matters.

Study notes:
- `paddress` is just a convenience wrapper over `phex_nz`; useful when scanning callsites in logging-heavy code.

## `sources/binutils-gdb/gdbserver/win32-aarch64-low.cc`
Purpose: Windows AArch64 low-level target backend for `gdbserver`, covering register mapping, thread context management, PC/single-step handling, and hardware breakpoint/watchpoint integration.

Important symbols/configuration:
- Global backend state:
  - `aarch64_debug_reg_state debug_reg_state`
  - process-global `aarch64_tdesc`
- `aarch64_notify_debug_reg_change` marks all process threads dirty so debug registers are refreshed on resume.
- `aarch64_insert_point` / `aarch64_remove_point` map generic breakpoint types to AArch64 hw debug register operations.
- `aarch64_get_thread_context` requests `full | floating | debug | extended` Windows context flags.
- `aarch64_prepare_to_resume` copies mirrored breakpoint/watchpoint registers into `CONTEXT::{Bvr,Bcr,Wvr,Wcr}`.
- `aarch64_mappings[]` maps GDB register numbers to `CONTEXT` offsets.
- `aarch64_arch_setup` queries registry value `"CP 4028"` to infer `ID_AA64DFR0_EL1` hardware breakpoint count, clamps to `ARM64_MAX_BREAKPOINTS`, and hardcodes watchpoints to `1`.

Dependencies:
- `win32-low.h` backend interface, Windows `CONTEXT`, `GetThreadContext`.
- AArch64 helpers from `arch/aarch64.h`, `nat/aarch64-hw-point.h`, `tdesc.h`.

Integration role:
- Fills `win32_target_ops the_low_target`, making this the architecture-specific plug-in used by generic Win32 server code.
- Supplies target description and expedited registers (`x29`, `sp`, `pc`) for remote register packets.

Risks:
- Uses global `debug_reg_state`/`aarch64_tdesc`, explicitly relying on Windows port limitations: no bi-arch, no multi-process.
- Registry-derived hw-breakpoint count can diverge from actual runtime capability.
- Comment says “thumb instruction” in AArch64 path when handling `len == 3`; likely copied wording, so treat that branch as compatibility logic rather than architecture terminology.
- `aarch64_stopped_by_watchpoint` depends on Win32 exception metadata shape (`ExceptionCode`, `NumberParameters`).

Study notes:
- Compare this with other `win32-*-low.cc` files to understand the common `win32_target_ops` contract.
- `prepare_to_resume` is deferred-update design: state changes only mark threads dirty until resume time.

## `sources/binutils-gdb/gdbserver/win32-i386-low.cc`
Purpose: Windows x86/x86_64 low-level target backend, including WOW64 handling, debug-register watchpoints, register mapping to Win32 contexts, and PC/single-step operations.

Important symbols/configuration:
- Global state:
  - `x86_debug_reg_state debug_reg_state`
  - `win32_tdesc`
  - `wow64_win32_tdesc` on 64-bit builds
  - `x86_dr_low` vtable connecting generic x86 debug-register helpers to Win32 context access.
- `i386_insert_point` / `i386_remove_point` support hardware breakpoints and write/access watchpoints via `x86_dr_*`.
- `i386_get_thread_context` retries without `CONTEXT_EXTENDED_REGISTERS` if Windows rejects that flag.
- Separate `i386_mappings[]` and `amd64_mappings[]` translate GDB regnums into `WOW64_CONTEXT` or `CONTEXT` offsets.
- Special register handling:
  - `is_fiseg_register`, `is_fop_register`, `is_segment_register`
  - fetch/store masks width mismatches because GDB models some 16-bit fields as 32-bit registers.
- `i386_arch_setup` creates both AMD64 and i386 target descriptions with SSE xstate masks.
- Software breakpoint opcode is `0xCC`.

Dependencies:
- `win32-low.h`, `x86-low.h`, `gdbsupport/x86-xstate.h`, `arch/{amd64,i386}.h`, `x86-tdesc.h`.
- Win32 context APIs and WOW64 context layout.

Integration role:
- Provides the x86-family implementation of `win32_target_ops the_low_target`.
- Bridges generic x86 debug-register/watchpoint logic into Windows thread contexts and supports both native 64-bit and WOW64 inferiors.

Risks:
- Global state again assumes single-process/non-biarch behavior.
- Correctness depends on precise register-number-to-context-offset tables; any target-description mismatch would corrupt register access.
- WOW64/native split is pervasive; bugs here would likely be architecture-mode specific.
- Segment/FPU special-case copying is subtle and easy to regress because Win32 storage width differs from GDB logical register width.

Study notes:
- The most important logic is not the basic mapping arrays but the exceptions around FPU/segment registers and WOW64 context selection.
- `x86_dr_low` is the adapter point to inspect if tracing how generic x86 watchpoint code reaches Windows-specific register storage.
