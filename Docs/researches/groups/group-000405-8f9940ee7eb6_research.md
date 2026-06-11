## `sources/binutils-gdb/gdbserver/configure.ac`
- Autoconf entrypoint for building `gdbserver` and `gdbreplay`; establishes C/C++ toolchains, canonical build/host/target triplets, generated `config.h`, dependency directories, gettext plumbing, and `Makefile`.
- Key configuration gates: mandatory C++17 via `AX_CXX_COMPILE_STDCXX(17, , mandatory)`, ptrace capability probes, thread-db/libdl selection, XML target-description enablement, `__sync_*` builtin detection, `-fvisibility=hidden` support, and optional in-process agent (`--enable-inprocess-agent`).
- Depends heavily on shared GDB/binutils macros such as `GDB_AC_COMMON`, `GDB_AC_PTRACE`, `GDBSERVER_HAVE_THREAD_DB_TYPE`, plus target-specific data sourced from `configure.srv`.
- Integration role: converts target/host feature probes into preprocessor defines like `HAVE_LINUX_REGSETS`, `HAVE_PTRACE_GETREGS`, `USE_THREAD_DB`, `USE_XML`, `HAVE_SYNC_BUILTINS`, and substituted make variables like `GDBSERVER_DEPFILES`, `GDBSERVER_LIBS`, `IPA_DEPFILES`.
- Risks/study notes: Android ELF type handling is explicitly special-cased to avoid broken `<elf.h>`/`<linux/elf.h>` interactions; thread-db linkage behavior changes depending on `dlopen` availability; AArch/x86/m68k supplemental feature probes here directly influence later low-level register/debug code paths.

## `sources/binutils-gdb/gdbserver/debug.cc`
- Implements gdbserver debug-output state and sinks: global toggles, output-file selection, printf-style formatting, flushing, raw writes, and one-shot suppression of next remote packet log.
- Important globals: `remote_debug`, `suppressed_remote_debug`, `debug_threads`, `debug_timestamp`, `debug_print_depth`, and static `debug_file` defaulting to `stderr`; some are compiled out for `IN_PROCESS_AGENT`.
- `debug_set_output` swaps log destinations safely and falls back to `stderr` with `debug_printf` on failure; `debug_vprintf` optionally prefixes steady-clock timestamps and tracks newline state with a static `new_line`.
- Integration role: backing implementation for macros declared in `debug.h` and `gdbsupport/common-debug.h`; `debug_write` exists specifically for async-signal-safe output via `write(2)`.
- Risks/study notes: comments explicitly note `debug_vprintf` newline tracking is not thread-safe and unsuitable as-is for IPA; timestamp source is monotonic time-since-epoch of `steady_clock`, so values are relative rather than wall-clock.

## `sources/binutils-gdb/gdbserver/debug.h`
- Declares gdbserver debug controls and convenience macros for remote/thread logging.
- Important symbols: `remote_debug`, `suppressed_remote_debug`, `debug_threads`, `debug_timestamp`, `debug_set_output`, `debug_flush`, `debug_write`, `suppress_next_putpkt_log`, plus macros `remote_debug_printf`, `threads_debug_printf`, and `THREADS_SCOPED_DEBUG_ENTER_EXIT`.
- Depends on shared debug helpers from `gdbsupport/common-debug.h` for `debug_prefixed_printf_cond` and `scoped_debug_enter_exit`; also exposes `using_threads` from elsewhere.
- Integration role: lightweight front door used throughout server code to gate subsystem-specific tracing without manually checking booleans at each callsite.
- Risks/study notes: `suppressed_remote_debug` semantics are “next packet only”; callers must understand it is reset by logging code elsewhere, not here.

## `sources/binutils-gdb/gdbserver/dll.cc`
- Maintains per-process loaded DLL bookkeeping for remote library tracking.
- Core operations: `loaded_dll` appends a `dll_info` to `process_info::all_dlls` and marks `dlls_changed`; `unloaded_dll` finds matching entries by base address or name and erases them.
- Depends on `process_info`, `current_process()`, `gdb_assert`, and `std::find_if`; uses `UNSPECIFIED_CORE_ADDR` as a sentinel for “ignore base address”.
- Integration role: feeds process library-change state likely consumed by remote library enumeration/reporting code via `all_dlls` and `dlls_changed`.
- Risks/study notes: unload matching is intentionally permissive and removes the first DLL matching either base or name; missing `loaded_dll` events are tolerated, motivated by observed WOW64 behavior with unnamed DLL unloads.

## `sources/binutils-gdb/gdbserver/dll.h`
- Declares the minimal DLL-tracking model used by gdbserver.
- Important symbols: `dll_info` with `std::string name` and `CORE_ADDR base_addr`, plus overloads of `loaded_dll`/`unloaded_dll` for current-process and explicit-process use.
- Depends on `CORE_ADDR`, `std::string`, `std::list`, and forward-declared `process_info`.
- Integration role: embedded into `process_info` as `all_dlls`, forming the ABI-neutral representation of shared-library load state.
- Risks/study notes: matching/removal policy is implemented in `dll.cc`; header alone does not encode uniqueness guarantees for `(name, base_addr)`.

## `sources/binutils-gdb/gdbserver/fork-child.cc`
- Supplies Unix fork lifecycle hooks used when gdbserver spawns an inferior.
- Key hooks: `prefork_hook` resets signal handlers and clears `client_state.cont_thread`; `postfork_child_hook` calls `gdb_setpgid`; `post_fork_inferior` hands terminal foreground ownership to child, marks `process_info::starting_up`, runs `startup_inferior`, updates current-thread status, and announces the created process.
- Depends on job-control helpers, fork-inferior interfaces, client/process/thread globals, terminal APIs (`tcgetpgrp`, `tcsetpgrp`), and `signal`.
- Integration role: bridges generic inferior-launch machinery with gdbserver runtime state so register/memory access is deferred until architecture detection/startup completes.
- Risks/study notes: terminal handoff is conditional on `SIGTTOU`; `starting_up` is intentionally not scoped-restored because failure paths may delete the process object before unwinding.

## `sources/binutils-gdb/gdbserver/gdb_proc_service.h`
- Provides a gdbserver-local replacement `ps_prochandle` for systems lacking native `<proc_service.h>`.
- The struct is intentionally empty; comment states all context is derived from the current inferior rather than stored in the handle.
- Depends on shared declarations from `gdbsupport/gdb_proc_service.h`.
- Integration role: satisfies `libthread_db` / proc-service API signatures used by low-level thread/TLS helpers without carrying per-handle state.
- Risks/study notes: emptiness means all consumers must rely on ambient globals/current inferior, which keeps the ABI small but couples behavior to global execution context.

## `sources/binutils-gdb/gdbserver/gdbreplay.cc`
- Standalone program that replays GDB remote protocol traffic from a logfile to a live GDB connection.
- Important functions: `remote_open` listens on `HOST:PORT` (or uses stdio on non-Windows), `logchar` decodes escaped logfile characters, `expect` validates incoming GDB traffic against log contents, `play` recalculates packet checksums and sends logged replies, and `captured_main` drives option parsing and replay loop.
- Depends on generated `config.h`, GDB support networking/RSP helpers (`parse_connection_spec`, `fromhex`, `tohex`, `scoped_free_addrinfo`, `gdb_exception`), socket APIs, and optional Win32 socket setup.
- Integration role: debugging/diagnostics companion to gdbserver rather than the server itself; reproduces packet traces created by GDB’s `set remotelogfile`.
- Risks/study notes: replay is line-format sensitive and aborts on sync mismatches; `play` rewrites checksums from payload instead of trusting logfile values; TCP path mutates the resolved listen address to `INADDR_ANY`/`in6addr_any`, so host portion is used for parsing/port resolution, not as a bind target.

## `sources/binutils-gdb/gdbserver/gdbthread.h`
- Declares gdbserver’s thread model and thread-iteration/switching APIs.
- `thread_info` stores `ptid_t id`, owning `process_info*`, target-private pointer, optional `regcache`, last resume/status, pending-status flag, active while-stepping tracepoint state, branch-trace pointer, and per-thread GDB options.
- Exposes search/iteration helpers (`find_thread_*`, `for_each_thread`, random selection), current-thread switching, and RAII restoration via `scoped_restore_current_thread`.
- Depends on intrusive-list infrastructure, `gdb::function_view`, `std::unique_ptr`, and forward declarations for tracing/regcache/process types.
- Risks/study notes: ownership is split between process intrusive lists and per-thread `unique_ptr` regcache; `target_data` remains raw `void *`, so lifetime and type safety are entirely external.

## `sources/binutils-gdb/gdbserver/hostio.cc`
- Implements remote `vFile:*` host-I/O packets: open/close, pread/pwrite, stat/lstat/fstat, unlink, readlink, and filesystem selection (`setfs`).
- Important parsing helpers: `require_filename` decodes hex-encoded pathnames with `HOSTIO_PATH_MAX` bounds, `require_int` parses hex integers with overflow checks, `require_data` unescapes binary packet payloads, and `require_valid_fd` constrains operations to descriptors gdbserver opened itself.
- Depends on `gdbsupport/fileio.h` conversion helpers between remote fileio protocol and host errno/flags/modes, plus `the_target` multifs hooks for operations scoped to an inferior filesystem namespace.
- Integration role: packet dispatcher `handle_vFile` mutates the incoming packet buffer into protocol replies (`F...`) and optionally returns adjusted packet lengths for replies containing escaped binary data.
- Risks/study notes: `open_fds` is process-global, not obviously per-GDB-connection except for `hostio_fs_pid` reset in `hostio_handle_new_gdb_connection`; partial reply handling is careful for `pread` but hard-fails for oversized structured replies like `stat`; parsing assumes hex fields are comma-delimited and rejects overflow aggressively.

## `sources/binutils-gdb/gdbserver/hostio.h`
- Small interface for host-I/O packet handling.
- Exposes `hostio_handle_new_gdb_connection()` for per-connection reset and `handle_vFile(char *, int, int *)` as the packet dispatcher.
- Integration role: lets the main remote protocol engine route `vFile:*` packets into a dedicated implementation module.
- Risks/study notes: API is buffer-mutation based; callers must provide writable packet storage and track `new_packet_len` when handlers emit binary/escaped payloads.

## `sources/binutils-gdb/gdbserver/i387-fp.cc`
- Implements x87/SSE/XSAVE register-set marshalling between `regcache` and native x86 save areas (`fsave`, `fxsave`, `xsave`), including AVX/AVX-512/PKRU support.
- Important state: global `x86_xstate_bv` defaulting to SSE, `xsave_layout`, and internal layouts `i387_fsave`, `i387_fxsave`, `i387_xsave`; conversion functions include `i387_cache_to_*`, `i387_*_to_cache`, `i387_ftag`, and `i387_get_xsave_storage`.
- Depends on register-description lookup (`find_regno`, `register_size`), raw/supply/collect helpers, x86 xstate constants/layout types from `gdbsupport/x86-xstate.h` and `nat/x86-xstate.h`.
- Integration role: architecture-specific glue between ptrace/kernel XSAVE buffers and GDB’s normalized register cache, with special handling for simplified `ftag`, preserved reserved bits, and sparse xstate components driven by `xstate_bv`.
- Risks/study notes: behavior is subtle around `xstate_bv` clearing and partial component updates; comments note reserved bits are preserved in control registers but promptly discarded by gdbserver at a higher layer; correct operation depends on `xsave_layout` having been initialized elsewhere from CPUID.

## `sources/binutils-gdb/gdbserver/i387-fp.h`
- Declares the x86 floating-point/state conversion helpers implemented in `i387-fp.cc`.
- Important API groups: fsave/fxsave/xsave cache conversions and `i387_get_xsave_storage()` returning pointers to mutable global XSAVE mask/layout storage.
- Depends on forward-declared `regcache` and `x86_xsave_layout`, and uses `std::pair<uint64_t *, x86_xsave_layout *>`.
- Integration role: shared header for x86 Linux low-level code that needs to populate/fetch kernel register-set buffers.
- Risks/study notes: returned storage pointers expose mutable global state, so initialization order and architecture probing matter.

## `sources/binutils-gdb/gdbserver/inferiors.cc`
- Implements process/thread container management for gdbserver inferiors, including current-process/current-thread globals and inferior CWD state.
- Important flows: `process_info::add_thread` inserts into both intrusive list and ptid map; `remove_thread` tears down branch tracing, queued stop replies, current-thread state, and map/list membership; process helpers add/remove/search processes and answer “started vs attached” queries.
- Depends on `process_info`/`thread_info` declarations, intrusive-list containers, breakpoint/symbol-cache cleanup hooks, and common inferior/thread utilities.
- Integration role: central ownership layer used by architecture backends, protocol handlers, and fork/attach code to navigate/process execution state efficiently.
- Risks/study notes: list iteration APIs are mutation-safe by precomputing `next`; `find_thread_in_random` uses `rand()` and global thread state, so selection is nondeterministic and not obviously reproducible; `switch_to_thread(nullptr)` also clears current process.

## `sources/binutils-gdb/gdbserver/inferiors.h`
- Declares `process_info` and the public inferior-management API.
- `process_info` holds pid/attach state, detach flag, symbol cache, breakpoint lists, syscall filter vector, target description pointer, target-private data, DLL tracking, startup flag, and private thread containers/map.
- Exposes process traversal/search helpers, thread add/remove/find/iterate methods, current process/thread globals, process switching, and inferior CWD setter.
- Depends on intrusive lists, GDB unordered_map, DLL model, and multiple forward-declared runtime structures.
- Risks/study notes: much of the state is raw-pointer managed (`symbol_cache`, breakpoint lists, `priv`, `tdesc`), so destruction discipline lives in implementation code rather than types.

## `sources/binutils-gdb/gdbserver/linux-aarch32-low.cc`
- AArch32/Linux low-level register-set and breakpoint support used directly and also by mixed AArch64 code when debugging 32-bit inferiors.
- Important functionality: fill/store general registers and VFP regsets, register-set descriptors for `PTRACE_GETREGSET`, Thumb/Thumb2/ARM breakpoint detection and encoding, and breakpoint-kind derivation from PC/current CPSR state.
- Depends on ARM architecture constants/macros (`ARM_*`, `IS_THUMB_ADDR`, `thumb_insn_size`), `linux-low.h`, ptrace note types, and target memory access via `the_target`.
- Integration role: provides `regs_info_aarch32` and breakpoint helpers consumed by AArch32-specific paths and by `linux-aarch64-low.cc` when the inferior is 32-bit.
- Risks/study notes: Android/Bionic `<elf.h>` conflict is handled by avoiding inclusion when `ELFMAG0` is already visible; CPSR reserved bits 20-23 are preserved/cleared carefully when moving between regcache and kernel regset.

## `sources/binutils-gdb/gdbserver/linux-aarch32-low.h`
- Declares AArch32/Linux regset helpers, breakpoint helpers, thumb-mode query, architecture init, and exported `regs_info_aarch32`.
- Integration role: shared bridge between pure AArch32 support and hybrid AArch64 server code that may debug compat-mode tasks.
- Risks/study notes: breakpoint-kind APIs mutate `CORE_ADDR *pcptr` for Thumb canonicalization, so callers must account for adjusted addresses.

## `sources/binutils-gdb/gdbserver/linux-aarch32-tdesc.cc`
- Builds and caches the single Linux AArch32 target description used here.
- `aarch32_linux_read_description()` lazily calls `aarch32_create_target_description(false)`, sets expedited registers `{ "r11", "sp", "pc" }`, and tags the description with `GDB_OSABI_LINUX`; `is_aarch32_linux_description()` compares pointer identity.
- Depends on target-description builders from `tdesc.h` and `arch/aarch32.h`.
- Integration role: supplies the `target_desc` assigned by AArch32 or compat-mode setup code.
- Risks/study notes: description identity is singleton-pointer based, so `is_aarch32_linux_description` only recognizes this exact cached instance.

## `sources/binutils-gdb/gdbserver/linux-aarch32-tdesc.h`
- Header for Linux AArch32 target-description accessors.
- Exposes `aarch32_linux_read_description()` and `is_aarch32_linux_description(const target_desc *)`.
- Integration role: lets low-level runtime and feature-selection code request or identify the canonical compat target description.
- Risks/study notes: no feature-parameterization here; this path represents a fixed AArch32 Linux register layout.

## `sources/binutils-gdb/gdbserver/linux-aarch64-ipa.cc`
- AArch64 in-process agent support for fast tracepoints: raw-register mapping, IPA target description, jump-pad allocation, and tracepoint initialization.
- Important symbols: `aarch64_ft_collect_regmap`, `supply_fast_tracepoint_registers`, `get_raw_reg`, `get_ipa_tdesc`, `alloc_jump_pad_buffer`, and `initialize_low_tracepoint`.
- Depends on tracepoint runtime, `linux-aarch64-tdesc.h`, `getauxval(AT_PHDR)`/`mmap`, and the jump-pad register layout agreed with `linux-aarch64-low.c`.
- Integration role: lives inside the injected in-process agent library, translating collector-saved register blocks into GDB regcache layout and ensuring executable jump-pad memory is placed within branch reach.
- Risks/study notes: comments explicitly say SVE, pointer authentication, MTE, and TLS are not yet supported in IPA mode; `get_ipa_tdesc` ignores its index because only one IPA tdesc exists here.

## `sources/binutils-gdb/gdbserver/linux-aarch64-low.cc`
- Main AArch64/Linux gdbserver backend: target class implementation, register-set setup, breakpoint/watchpoint handling, signal/thread/TLS helpers, fast tracepoint jump-pad generation, and expression-bytecode emission.
- Important architecture-facing pieces: `aarch64_target` overrides for PC/breakpoints/range stepping/syscalls/memory tagging; feature-driven regset table (`NT_PRSTATUS`, `NT_FPREGSET`, `NT_ARM_SVE`, `NT_ARM_ZA`, `NT_ARM_ZT`, PAC, MTE, TLS, GCS, FPMR); target-description selection via `aarch64_linux_read_description(features)` or AArch32 compat; and `arch_process_info::debug_reg_state` for hardware bp/wp mirrors.
- Fast tracepoint support is substantial: it emits AArch64 instructions programmatically, relocates PC-relative instructions, saves/restores GPR/FPR/system state, spins on a shared lock, calls the collector, and exposes an `emit_ops` implementation for expression compilation.
- Depends on many nat/arch helpers: ptrace/hwcap/SVE/ZA/ZT/GCS/MTE/TLS support, ARM compat helpers, pointer-auth masking, tracepoint machinery, instruction encoder/relocator, and shared inferior/thread globals.
- Risks/study notes: this file mixes 64-bit and 32-bit inferior support, so many code paths branch on target description width; register-set availability and sizes are runtime-mutated from hwcap data; fast-trace relocation only succeeds for patterns understood by the instruction visitor; watchpoint stopped-address matching strips top-byte/PAC bits before comparison.

## `sources/binutils-gdb/gdbserver/linux-aarch64-tdesc.cc`
- Constructs and caches Linux AArch64 target descriptions keyed by `aarch64_features`.
- Validates `features.vq` and `features.svq` against `AARCH64_MAX_SVE_VQ`, creates descriptions with `aarch64_create_target_description(features)`, and configures expedited registers starting with `x29`, `sp`, `pc`, optionally `vg`/`svg`.
- Depends on `gdb::unordered_map`, `arch/aarch64.h`, and target-description helpers from `tdesc.h`.
- Integration role: shared by gdbserver and IPA to materialize a feature-accurate register schema for AArch64 tasks, including scalable vector/matrix extensions.
- Risks/study notes: cache lifetime is function-local static to avoid global-initialization issues when called from IPA constructors.

## `sources/binutils-gdb/gdbserver/linux-aarch64-tdesc.h`
- Declares the shared AArch64 target-description factory `aarch64_linux_read_description(const aarch64_features &features)`.
- Depends on `arch/aarch64.h` for the feature-key type.
- Integration role: common interface used by both server-side and in-process-agent AArch64 code.
- Risks/study notes: caller must supply a fully populated `aarch64_features` struct; feature mismatches change the target description identity and register schema.

## `sources/binutils-gdb/gdbserver/linux-amd64-ipa.cc`
- x86-64/x32 in-process agent support for fast tracepoints: saved-register mapping, IPA tdesc lookup from xstate index, jump-pad allocation, and description prewarming.
- Important symbols: `x86_64_ft_collect_regmap`, `supply_fast_tracepoint_registers`, `get_raw_reg`, `get_ipa_tdesc`, `alloc_jump_pad_buffer`, `initialize_low_tracepoint`.
- Depends on x86 xstate support, AMD64 target-description builders, and `mmap`; on x32 it manually searches low virtual addresses because `MAP_32BIT` is unavailable.
- Integration role: companion to server-side fast-tracepoint code, ensuring injected agent code can interpret collector register snapshots and get the same target description variants as gdbserver.
- Risks/study notes: allocation strategy is architecture-mode sensitive; on 64-bit it only guarantees reachability for code mapped in low 2GB, so high-address shared libraries may be out of range as comments note.

## `sources/binutils-gdb/gdbserver/linux-arc-low.cc`
- Linux ARC backend implementing target description setup, breakpoint encoding/detection, ptrace regset marshaling, and TLS lookup for `libthread_db`.
- Important pieces: `arc_target` overrides for PC and breakpoint support, singleton tdesc builder `arc_linux_read_description()`, `arc_fill_gregset`/`arc_store_gregset` based on `user_regs_struct`, optional ARCv2 extra regset (`NT_ARC_V2`) for `r30/r58/r59`, and `ps_get_thread_area`.
- Depends on ARC architecture description code, Linux ptrace/user-reg structs from `<linux/elf.h>`, `linux-low.h`, and target-description helpers.
- Integration role: exposes `arc_regs_info` and `the_linux_target` for ARC gdbserver builds, translating between GDB register names and Linux ARC ABI v3/v4 kernel regsets.
- Risks/study notes: the little-endian `arc_linux_trap_s` initializer appears suspicious because it uses `&& 0xFF` instead of `& 0xFF`; comments say endianness handling is intentional, so this line is worth close review. The gregset mapping is by register name instead of offsets, which is slower but resilient to struct layout changes.
