## `sources/binutils-gdb/sim/common/sim-trace.c`
- Purpose: implements simulator trace option parsing, per-state/per-CPU trace state lifecycle, trace line formatting, buffered input/result capture, symbol lookup, and disassembly-backed tracing.
- Important symbols: `trace_options` defines CLI surface (`--trace-*`, `-t`, `--trace-file`, optional `--trace-range`); `set_trace_option_mask` updates `STATE_TRACE_FLAGS` and every `CPU_TRACE_FLAGS`, then recomputes `trace_any_p`; `sim_install_trace`, `trace_init`, and `trace_uninstall` register/init/free the module.
- Trace data path: `trace_prefix` primes one instruction’s textual prefix and flushes an unfinished prior trace as `trace_fmt_instruction_incomplete`; `save_data` archives typed operands/results into `TRACE_INPUT_*`; `trace_results` prints buffered inputs/results with a `::` divider at `last_input`.
- Dependencies: uses simulator state macros from `sim-main.h`, I/O/error helpers from `sim-io.h`, options/module hooks from `sim-options.h`, BFD + `dis-asm.h` for symbol loading and disassembly, and `sim-fpu.h` for FP rendering.
- Integration role: this is the core implementation behind `sim-trace.h` macros; target simulators call `trace_prefix`, `trace_input_*`, and `trace_result_*`, while the framework handles formatting and routing to stderr or a trace file.
- Risks: several `sprintf`/`vsprintf` calls write into fixed buffers (`TRACE_PREFIX`, local `buf[256]`) and rely on post-write overflow checks; `save_data` only checks `TRACE_INPUT_FMT` capacity before `memcpy`, so large or miscounted payloads could overrun `trace_input_data`; `trace_input_fpu*`/`trace_result_fpu1` store `sim_fpu` as `double` despite `trace_fmt_fpu` comment saying this is a workaround.
- Study notes: `--trace-semantics` is composite and toggles ALU/FPU/VPU/MEMORY/BRANCH; `--trace-linenum` implicitly enables instruction tracing; `trace_disasm` lazily caches the target disassembler per BFD; `trace_sym_value` is a linear search over cached symbols.

## `sources/binutils-gdb/sim/common/sim-trace.h`
- Purpose: declares the trace ABI used by simulators and exposes macro front-ends for state-level tracing, CPU-level tracing, ALU/FPU/branch helpers, and debug output.
- Important symbols: trace category enum (`TRACE_INSN_IDX` through `TRACE_DEBUG_IDX`) defines stable bit positions; `TRACE_USEFUL_MASK` controls what `-t` means; `WITH_TRACE_*` and `TRACE_*_P` macros gate compiled-in vs enabled-at-runtime tracing.
- Data model: `TRACE_DATA` stores summary flag state, per-category flag bytes, trace output file, formatted prefix buffer, a small typed input/result scratch buffer, optional address-range filter, and cached disassembler state (`dis_bfd`, `disassembler`, `dis_info`).
- Dependencies: requires BFD/disassembler headers and simulator-wide types/macros (`SIM_DESC`, `sim_cpu`, `ADDR_RANGE`, `unsigned_word`, `fp_word`, `_sim_fpu`).
- Integration role: most simulators should consume this header rather than calling low-level formatting directly; macros such as `TRACE_ALU_INPUT*`, `TRACE_FP_RESULT*`, `TRACE_BRANCH_RESULT`, and `TRACE_DISASM` are the expected instrumentation surface.
- Risks: `MAX_TRACE_VALUES` defaults to 32 and `trace_flags` is byte-per-flag, so category growth is bounded and bitmask math assumes the enum stays within that space; `TRACE_INPUT_*` arrays are fixed at 16 slots, matching the implementation’s fragile buffering limit.
- Study notes: there are parallel “system” (`STRACE_*`) and “CPU” (`TRACE_*`) namespaces sharing the same bit indices; `DEBUG_P` and `sim_debug_printf` are colocated here rather than a separate debug header.

## `sources/binutils-gdb/sim/common/sim-types.h`
- Purpose: centralizes simulator integer and machine-sized typedefs so common code can compile against target word/address/cell/floating-point widths selected at configure time.
- Important symbols/configuration: `WITH_TARGET_WORD_BITSIZE`, `WITH_TARGET_ADDRESS_BITSIZE`, `WITH_TARGET_CELL_BITSIZE`, and `WITH_TARGET_FLOATING_POINT_BITSIZE` choose `unsigned_word`, `address_word`, `cell_word`, and `fp_word`; `PRI*` macros derive matching `printf` format fragments.
- Dependencies: includes `<stdint.h>` and `symcat.h`; hard-errors when `SIM_COMMON_BUILD` is defined because this header depends on target-specific configure constants.
- Integration role: this header defines the scalar ABI that tracing, memory, and syscall code use when moving values between host-side framework code and target-visible types.
- Risks: type availability is compile-time conditional with no fallback if a width macro is unset or unsupported; `unsigned128`/`signed128` are simple structs, not arithmetic types, so callers must not assume native 128-bit behavior.
- Study notes: `UNSIGNED32/64` and `SIGNED32/64` normalize literal suffixes across MSVC and non-MSVC builds; `address_word` is explicitly aliased to `unsigned_address`.

## `sources/binutils-gdb/sim/common/sim-utils.c`
- Purpose: provides common simulator utility routines for allocation, simulator state allocation/freeing, CPU lookup, per-CPU message prefixing, executable/BFD analysis, elapsed-time measurement, formatted command dispatch, and enum-to-string helpers.
- Important symbols: `sim_state_alloc_extra` initializes `SIM_DESC` core fields and optional arch-private storage; `sim_analyze_program` opens/duplicates a BFD, validates object format, records architecture/start address, and locates `.text`; `sim_elapsed_time_get`/`sim_elapsed_time_since` abstract CPU-time vs wall-time timing.
- Dependencies: uses `xcalloc`, `freeargv`, BFD APIs, `sim-main.h` state macros, and `sim-assert.h`; optional timing behavior depends on `HAVE_GETRUSAGE`, `HAVE_TIME`, and related config macros.
- Integration role: this file is framework glue for simulator startup and program-loading flows; `sim_analyze_program` prepares the BFD/text-section metadata later consumed by tracing and symbol lookup.
- Risks: `sim_cpu_msg_prefix` caches a single static buffer reused across calls, so output is not reentrant/thread-safe; `sim_state_free` frees high-level strings/envp but the visible code does not free `STATE_ARCH_DATA`; `sim_analyze_program` only records the first section literally named `.text`.
- Study notes: after opening and analyzing the BFD, `bfd_cache_close` is used rather than closing ownership immediately; `map_to_str`/`access_to_str`/`transfer_to_str` stringify simulator enum values and fall back to formatted numeric strings for unknown cases.

## `sources/binutils-gdb/sim/common/sim-utils.h`
- Purpose: declares common utility helpers used across simulator code and exposes zero-initializing allocation macros.
- Important symbols: `zalloc`, `ZALLOC`, `NZALLOC`; elapsed-time API via opaque `SIM_ELAPSED_TIME`; program-analysis entrypoint `sim_analyze_program`; callback-driven loader API `sim_load_file`; formatted command wrapper `sim_do_commandf`.
- Dependencies: relies on `SIM_DESC`, `SIM_RC`, `host_callback`, `struct bfd`, and `ATTRIBUTE_PRINTF` from surrounding simulator headers.
- Integration role: this is the public header for utility services used by module installers, loaders, and diagnostic/reporting code.
- Risks: `sim_load_file` is declared here but not visible in this subset, so callers depend on external behavior for BFD ownership, LMA/VMA semantics, and load failure reporting.
- Study notes: the `sim_write_fn` callback uses `uint64_t` addresses/lengths, which is wider than some target machine types and suggests the loader interface is host-side and generic.

## `sources/binutils-gdb/sim/common/sim-watch.c`
- Purpose: implements generic simulator watchpoints with CLI option generation, creation/deletion/listing, event scheduling, and breakpoint/interrupt delivery.
- Important symbols: watchpoint option encoding is computed by `option_to_type`, `option_to_interrupt_nr`, and `type_to_option`; `do_watchpoint_create` parses prefixes (`+` periodic, `!` outside/not-within) and numeric args; `schedule_watchpoint` dispatches to `sim_events_watch_pc`, `sim_events_watch_clock`, or `sim_events_schedule`.
- Dependencies: uses simulator option framework (`sim-options.h`), event subsystem (`sim_events_*` via `sim-main.h`), signal/halt machinery (`sim-signal.h`, `sim_engine_halt`), and allocation helpers (`ZALLOC`, `asprintf`).
- Integration role: `sim_watchpoint_install` registers base commands plus dynamically synthesized `watch-<type>-<action>` options based on `interrupt_names`; targets can supply custom interrupt names/handlers or use the default GDB trap behavior.
- Risks: dynamically allocated option names/docs added in `sim_watchpoint_install` are not freed in visible code; parsing uses `strtoul` with minimal validation; `do_watchpoint_delete` matches by `ident` or `type`, so callers using type deletion intentionally remove all watchpoints of that type.
- Study notes: a special interrupt number equal to `nr_interrupts` means “breakpoint” rather than target interrupt; `sim_watchpoint_init` reschedules previously configured watchpoints after event subsystem reset.

## `sources/binutils-gdb/sim/common/sim-watch.h`
- Purpose: defines watchpoint types, linked-list storage for active watchpoints, and the watchpoint module installation hook.
- Important symbols: `watchpoint_type` supports `pc`, `clock`, and `cycles`; `sim_watch_point` stores identity, action selection (`interrupt_nr`), periodic/within flags, numeric arguments, scheduled event handle, and linked-list next pointer; `sim_watchpoints` aggregates handler metadata and list head.
- Dependencies: depends on simulator event types (`sim_event`, `sim_event_handler`) and module-install macro types.
- Integration role: target simulators embed or expose `sim_watchpoints` through state macros and optionally override `interrupt_handler`/`interrupt_names` before calling `sim_watchpoint_install`.
- Risks: comments describe future generalization for register watchpoints, but the visible ABI only models PC/time/cycle cases; `interrupt_nr` uses `nr_interrupts` as an overloaded sentinel for breakpoint behavior.
- Study notes: the handler receives a pointer into the interrupt-name vector according to comments, which is an unusual ABI detail worth checking when tracing target-specific handlers.

## `sources/binutils-gdb/sim/common/syscall.c`
- Purpose: performs host-side emulation of target syscalls through the generic `host_callback`/`CB_SYSCALL` interface, including argument marshalling, path extraction, file I/O, `stat` translation, pipe creation, process metadata, and limited signal/time support.
- Important symbols: `cb_get_string` fetches NUL-terminated target memory one byte at a time; `get_path` prepends `simulator_sysroot` to absolute paths; `cb_syscall` is the main dispatcher using `cb_target_to_host_syscall`.
- Dependencies: relies heavily on `sim/callback.h` callbacks for memory access, fd I/O, errno translation, signal translation, stat translation, and target endianness storage; uses POSIX headers for host syscalls and structs.
- Integration role: this is a cross-target bridge between simulator or remote target syscall traps and host OS behavior; target-specific syscall-number maps feed the dispatcher through callback translation functions.
- Risks: unsupported syscalls mostly return `ENOSYS`; `get_path`’s absolute-path prefixing uses `memmove(buf + sysroot_len, buf, sysroot_len)`, which only shifts `sysroot_len` bytes rather than the whole path string and looks suspicious for long absolute paths; file transfers chunk at `4096` bytes and depend on repeated `read_mem`/`write_mem` success; `TWORD`/`TADDR` are fixed to host `long`/`unsigned long`, not target-width aware.
- Study notes: some calls intentionally defer behavior to the simulator (`CB_SYS_exit`, self-`kill`); `argv`/`envp` marshalling uses double NUL delimiters; `pipe` writes two target-endian ints into target memory and closes host fds if that write fails.

## `sources/binutils-gdb/sim/common/target-newlib-errno.c`
- Purpose: provides the host-to-newlib errno mapping table used by callback translation code.
- Important symbols: `cb_init_errno_map[]` entries are `{ symbolic_name, host_errno_macro, target_newlib_errno_number }` guarded by `#ifdef` so the table adapts to host libc availability.
- Dependencies: includes `<errno.h>` and `sim/callback.h` for `CB_TARGET_DEFS_MAP`.
- Integration role: this table is initialization data, not logic; callback setup can consume it to translate host `errno` values into target-visible newlib/libgloss numbers.
- Risks: host-side conditional compilation means some target errno names may be absent if the host libc lacks the macro; duplicate semantic mappings exist (`EAGAIN` and `EWOULDBLOCK` both map to 11 when both are defined).
- Study notes: the file is script-generated (`gennltvals.py`), so edits should happen in the generator/source data, not manually.

## `sources/binutils-gdb/sim/common/target-newlib-open.c`
- Purpose: provides host open-flag to newlib/libgloss open-flag mapping data.
- Important symbols: `cb_init_open_map[]` pairs host `O_*` macros with target numeric constants; `O_ACCMODE` is expressed as `(0|1|2)` to model the combined mask rather than one literal.
- Dependencies: includes `<fcntl.h>` and `sim/callback.h`.
- Integration role: callback translation code can use this table when converting target open flags to host flags and vice versa for remote/syscall emulation.
- Risks: some host flags are optional and conditionally present; numeric target values are ABI data, so generator drift would directly break syscall compatibility.
- Study notes: `O_EXEC` and `O_SEARCH` both map to `0x400000` in this generated view, reflecting target ABI aliasing.

## `sources/binutils-gdb/sim/common/target-newlib-signal.c`
- Purpose: supplies host signal to newlib/libgloss signal-number mapping data.
- Important symbols: `cb_init_signal_map[]` contains signal name, host macro value, and target signal number; entries are `#ifdef`-guarded per host availability.
- Dependencies: `<signal.h>` and `sim/callback.h`.
- Integration role: used by callback translation for signal delivery/reporting, notably in syscall paths like `kill` and simulator stop reasons.
- Risks: hosts may define aliases separately (`SIGABRT`/`SIGIOT`, `SIGCHLD`/`SIGCLD`, `SIGIO`/`SIGPOLL`), so the table may contain multiple host names mapping to one target number; unsupported host signals simply disappear from the build.
- Study notes: script-generated static data only; no runtime logic in this file.

## `sources/binutils-gdb/sim/common/target-newlib-syscall.c`
- Purpose: defines target-specific syscall-number maps for multiple newlib/libgloss ABIs (`cr16`, `d10v`, `mcore`, `riscv`, `sh`, `v850`, and a generic init map).
- Important symbols: each `cb_*_syscall_map[]` table maps a `CB_SYS_*` enum to a target syscall number macro from `target-newlib-syscall.h`; the RISC-V table is notably broader and includes Linux-like calls such as `openat`, `mmap`, `clock_gettime64`, `writev`.
- Dependencies: `sim/callback.h` plus the generated macro definitions in `target-newlib-syscall.h`.
- Integration role: this data drives `cb_target_to_host_syscall`/related translation so generic syscall execution in `syscall.c` can interpret trap numbers from different target ABIs.
- Risks: tables are generator-owned; if the corresponding callback dispatcher lacks support for listed `CB_SYS_*` operations, translation succeeds but execution may still end in `ENOSYS`; ABI numbers are target-contract data and must stay synchronized with newlib/libgloss.
- Study notes: there is visible heterogeneity across targets, from legacy small syscall sets to the much richer RISC-V map, which suggests simulator ports may share dispatcher code but expose very different guest ABIs.

## `sources/binutils-gdb/sim/common/target-newlib-syscall.h`
- Purpose: publishes the numeric syscall constants and table declarations consumed by the generated syscall-map source and potentially by other callback/target code.
- Important symbols: `extern CB_TARGET_DEFS_MAP ..._syscall_map[]` declarations plus `#define TARGET_NEWLIB_*_SYS_*` numeric constants for each supported target family.
- Dependencies: includes `sim/callback.h` solely for `CB_TARGET_DEFS_MAP`.
- Integration role: this header is the ABI catalog for syscall-number translation; `target-newlib-syscall.c` is effectively its data-instantiation companion.
- Risks: the header is large, generated, and easy to desynchronize conceptually from dispatcher support; numeric constants are part of guest ABI and cannot change without breaking binaries or semihosting expectations.
- Study notes: the generic `TARGET_NEWLIB_SYS_*` numbers differ from several target-specific numbers, so callers must choose the right table rather than assume one global numbering.

## `sources/binutils-gdb/sim/common/version.h`
- Purpose: declares the exported GDB version string.
- Important symbols: `extern const char version[];`.
- Dependencies: none beyond standard compilation.
- Integration role: consumers can report framework version information without embedding a copy.
- Risks: this is declaration-only; the definition must exist elsewhere or link will fail.
- Study notes: no simulator-specific logic here despite living under `sim/common`.

## `sources/binutils-gdb/sim/config.h.in`
- Purpose: autoconf template for simulator/common feature detection and build-time policy toggles.
- Important symbols/configuration: host capability macros (`HAVE_*`), package metadata (`PACKAGE_*`, `VERSION`, `PKGVERSION`), simulator policy knobs (`WITH_ASSERT`, `WITH_DEBUG`, `WITH_PROFILE`, `WITH_SMP`, `WITH_STDIO`, `WITH_TARGET_BYTE_ORDER`, `WITH_TRACE`, etc.), and portability typedef fallbacks (`gid_t`, `off_t`, `size_t`, etc.).
- Dependencies: generated from `configure.ac`/`autoheader`; downstream builds consume the realized `config.h`.
- Integration role: this file governs conditional compilation across the subset, e.g. timing paths in `sim-utils.c`, trace compile-time availability in `sim-trace.h`, and optional libc/syscall feature usage throughout simulator code.
- Risks: many behavior-affecting macros are global compile-time switches, so binary behavior can differ substantially across builds; some names like `WITH_TRACE` and target size/endianness macros are fundamental ABI/configuration inputs rather than incidental feature probes.
- Study notes: `WORDS_BIGENDIAN` is conditioned carefully for Apple universal builds; `WITH_TRACE` is the key top-level switch that decides whether trace code is merely dormant or compiled out.
