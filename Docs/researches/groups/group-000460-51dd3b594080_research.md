## `sources/binutils-gdb/gprofng/libcollector/configure.ac`
Purpose: Autoconf entrypoint for building `gprofng/libcollector` as a shared libtool-managed component.

Important symbols/configuration:
- `AC_INIT([gprofng], [BFD_VERSION])` ties versioning to `../../bfd/version.m4`.
- `AC_CONFIG_MACRO_DIRS([../../config ../..])`, `AC_CONFIG_AUX_DIR(../..)` reuse top-level binutils-gdb autotools machinery.
- `LT_INIT`, `AC_ENABLE_SHARED`, `AC_DISABLE_STATIC` make this library shared-only.
- Warning path: if `enable_shared != yes`, configure emits that profiling will be unavailable.
- `ACX_PROG_CC_WARNING_OPTS([-Wno-nonnull-compare], [GPROFNG_NO_NONNULL_COMPARE_CFLAGS])` detects a compiler flag and exports it for makefiles.
- Generates `Makefile` and `lib-config.h` from `../common/lib-config.h.in`.

Dependencies:
- Autoconf/Automake/Libtool.
- Top-level binutils config macros and version metadata.
- C and C++ compilers are both required.

Integration role:
- Controls whether `libcollector` can be built in a form usable for runtime interposition/profiling.
- Header generation likely feeds ABI/feature selection into the C sources below.

Risks:
- Shared-library requirement is hard: static-only builds explicitly lose profiling capability.
- Compiler-warning suppression is conditional; behavior may differ across toolchains.

Study notes:
- This file establishes that the rest of the subtree expects dynamic loading/interposition semantics, not static linking.
- `AC_CONFIG_SRCDIR(libcol_util.c)` anchors the package to this directory’s collector sources.

## `sources/binutils-gdb/gprofng/libcollector/descendants.h`
Purpose: Shared declarations for process-lineage/environment management used around fork/exec/descendant tracking.

Important symbols/configuration:
- `line_mode_t` defines lineage recording states:
  - `LM_DORMANT`: preserve env vars, don’t record.
  - `LM_CLOSED`: clear env vars, don’t record.
  - `LM_TRACK_LINEAGE`: preserve env vars and record.
- Globals:
  - `user_follow_mode`
  - `java_mode`
  - `dbg_current_mode`
  - `line_key`
  - `sp_env_backup`
- Reentrancy macros built on thread-specific data:
  - `INIT_REENTRANCE`, `CHCK_REENTRANCE`, `PUSH_REENTRANCE`, `POP_REENTRANCE`
- Environment API declarations:
  - backup/save/update/unset/print/allocation helpers.

Dependencies:
- POSIX/libdl headers plus collector-local headers: `gp-defs.h`, `gp-experiment.h`, `collector.h`, `memmgr.h`, `cc_libcollector.h`, `tsd.h`.

Integration role:
- Defines the environment propagation contract used by `envmgmt.c`.
- Exposes TSD-based recursion guards for interposed descendant-related code.

Risks:
- Global mutable state (`sp_env_backup`, mode flags) suggests ordering and lifecycle sensitivity.
- Reentrancy macros assume `line_key` was created and TSD storage is valid.

Study notes:
- This header is mostly control-plane/state definition; the actual mutation logic is in `envmgmt.c`.
- The collector preserves its own env knobs across exec/follow operations rather than relying only on in-process state.

## `sources/binutils-gdb/gprofng/libcollector/dispatcher.c`
Purpose: Central SIGPROF/timer/thread-interposition layer that multiplexes periodic profiling, hardware-counter checks, and thread lifecycle setup.

Important symbols/configuration:
- Dispatch states: `DISPATCH_NYI`, `DISPATCH_OFF`, `DISPATCH_ON`, `DISPATCH_TST`.
- Core handler: `collector_sigprof_dispatcher(int, siginfo_t*, void*)`.
- Timer state:
  - `collector_master_thread_timerid`
  - `itimer_period_requested`
  - `itimer_period_actual`
  - `dispatcher_key` TSD key storing per-thread `timer_t`.
- Interposed libc/libpthread entry points:
  - `sigaction`, `signal`, `sigset`
  - `setitimer`
  - `sigprocmask`, `thr_sigsetmask`, `pthread_sigmask`
  - `pthread_create`
  - clone wrapper via `__collector_ext_clone_pthread`
  - versioned symbol resolution using `dlvsym` for multiple GLIBC versions.
- Thread bootstrap wrapper:
  - `CollectorArgs`
  - `collector_root()` initializes TSD, unwind state, per-thread timer, HWC LWP state, then runs user function.
- Timer helpers:
  - `collector_timer_create`, `collector_timer_settime`, `collector_timer_gettime`.
- Signal protection:
  - `protect_profiling_signals()` strips `SIGPROF`/`HWCFUNCS_SIGNAL` from mask requests while profiling.

Dependencies:
- libc/libpthread/libdl/libtimer APIs, versioned GLIBC symbols.
- Collector runtime hooks such as `__collector_ext_hwc_check`, `__collector_ext_usage_sample`, `__collector_ext_profile_handler`, `__collector_resume`, `__collector_close_experiment`, `__collector_tsd_*`, `__collector_log_write`.
- Architecture-specific signal-context conversion for SPARC.

Integration role:
- This is the runtime arbiter that keeps collector-owned signals/timers functioning even when the target program manipulates them.
- Bridges periodic SIGPROF sampling with HWC overflow handling (`hwprofile.c`) and thread creation so new LWPs inherit profiling state.
- Enforces ABI-sensitive interposition through weak aliases and symbol-version wrappers.

Risks:
- Heavy interposition on core process/thread/signal APIs is fragile across libc implementations; code already special-cases musl and many GLIBC versions.
- Signal-handler code paths must remain async-signal-safe in practice, but they call into substantial collector logic.
- `__collector_ext_itimer_set` and install/deinstall logic depend on consistent timer ownership; application timer conflicts are explicitly overridden.
- Clone varargs decoding is flags-sensitive and easy to break if clone ABI expectations shift.

Study notes:
- `SIGPROF` is treated as reserved collector infrastructure; app attempts to use `timer_create(SIGPROF)` or `ITIMER_PROF` get `EBUSY` and warnings.
- Distinction between “dispatcher installed” and “dispatch active” matters: the handler may remain installed even when collection is paused or shutting down.
- The code is Linux/glibc-centric despite some architecture portability work.

## `sources/binutils-gdb/gprofng/libcollector/envmgmt.c`
Purpose: Manage collector-specific environment propagation and cleanup, especially around descendant processes and interposed `putenv`/`setenv`/`unsetenv`/`clearenv`.

Important symbols/configuration:
- Collector env variable groups:
  - `SP_ENV[]`: collector-private settings such as params, experiment name, follow spec, trace level.
  - `LD_ENV[]`: runtime-facing vars such as `LD_PRELOAD`, library path, `JAVA_TOOL_OPTIONS`.
  - parallel arrays `SP_PRELOAD`, `LD_PRELOAD`, `SP_LIBRARY_PATH`, `LD_LIBRARY_PATH`.
- Persistent state:
  - `sp_preloads[]`, `sp_libpaths[]`, `sp_env_backup`
  - counts such as `NUM_SP_ENV_VARS`, `NUM_LD_ENV_VARS`, etc.
- Core helpers:
  - `__collector_env_save_preloads()`
  - `__collector_env_backup()`, `__collector_env_backup_free()`
  - `__collector_env_allocate()`
  - `__collector_env_update()`
  - `__collector_env_unset()`
- String mutation helpers:
  - `env_prepend()`
  - `putenv_prepend()`
  - `env_strip()`
  - `env_ld_preload_strip()`
- Interposed weak aliases:
  - `putenv`, `setenv`, `unsetenv`, `clearenv` routed to collector wrappers.

Dependencies:
- `descendants.h` for shared mode/global declarations.
- Collector allocator/string/util wrappers through `CALL_UTIL`, `__collector_allocCSize`, `__collector_strdup`, etc.
- Environment constants/macros from included collector headers.

Integration role:
- Ensures descendant processes can keep or shed collector instrumentation depending on follow mode.
- Reinserts required preload/library/JVMTI options after environment mutations.
- Supports both whole-process `environ` mutation and caller-supplied `envp[]` arrays for exec-style flows.

Risks:
- `env_match()` looks suspicious: loop condition uses `__collector_strStartWith(envp[i], envvar)` and increments while true; correctness depends on that helper’s exact return convention.
- Environment stripping/prepending is substring-based, so partial-match false positives are possible.
- Comments explicitly note non-thread-safe paths.
- `__collector_env_unset(envp)` temporarily writes `"junk="` into `envp[idx]`, which is brittle if callers observe the array concurrently.

Study notes:
- There is a two-tier model: preserve collector-private `SP_*` vars, then derive outward-facing `LD_*`/`JAVA_TOOL_OPTIONS` entries from them.
- `user_follow_mode == FOLLOW_NONE` is the fast path that bypasses most reinjection logic.
- Backup/restore behavior differs depending on `allocate_env`: restore from live `environ` vs. from `sp_env_backup`.

## `sources/binutils-gdb/gprofng/libcollector/gethrtime.c`
Purpose: Provide the collector’s high-resolution monotonic clock function pointer.

Important symbols/configuration:
- `linux_gethrtime()` uses `clock_gettime`.
- Prefers `CLOCK_MONOTONIC_RAW` when available, else `CLOCK_MONOTONIC`.
- Exports writable function pointer:
  - `hrtime_t (*__collector_gethrtime)() = linux_gethrtime;`

Dependencies:
- `<time.h>`
- `gp-time.h` for `hrtime_t`.

Integration role:
- Common time source used across packet stamping, timer scheduling, size-management timeouts, and profiler event sequencing.

Risks:
- Function-pointer indirection implies other code may replace the clock source; that increases flexibility but also hidden coupling.
- No error logging on `clock_gettime` failure; returns `0`.

Study notes:
- This file is intentionally tiny but central: many other modules call `__collector_gethrtime` directly or via `collector_interface->getHiResTime`.

## `sources/binutils-gdb/gprofng/libcollector/heaptrace.c`
Purpose: Heap-allocation tracing module that interposes allocation APIs, records events, and registers itself with the collector module framework.

Important symbols/configuration:
- Packet schema:
  - `Heap_packet` with `Common_packet`, `Heap_type`, size, new/old addresses.
- Module wiring:
  - `module_interface` with `open_experiment`, `start/stop_data_collection`, `close_experiment`, `detach_experiment`.
  - registration in `__collector_module_init()`.
- Runtime state:
  - `collector_interface`
  - `heap_mode`
  - `start_range`, `end_range`
  - `heap_hndl`
  - thread-local `reentrance`
- Interposed allocators:
  - `malloc`, `free`, `realloc`, `memalign`, `calloc`, `valloc`
  - Java hook `__collector_heap_record`
- Real function resolution:
  - `init_heap_intf()` via `dlsym(RTLD_NEXT/RTLD_DEFAULT)`
  - `__libc_malloc/free/realloc` Linux startup fallback.

Dependencies:
- Collector interfaces for registration, frame unwinding, packet emission, logging, params parsing.
- `data_pckts.h` for packet/enum definitions.
- Dynamic linker for interposition.

Integration role:
- Emits heap tracing data records into a collector-owned profile data file.
- Writes heap packet schema metadata into the experiment log during `open_experiment`.
- Uses `collector_interface->getFrameInfo()` to tie heap events to call stacks.

Risks:
- Interposing allocators is highly recursion-prone; code relies on `__thread reentrance` and special startup fallbacks.
- Range filter parsing is simplistic and prints directly to `stderr` (`fprintf(stderr, "Range: ...")`), which is notable for a profiling library.
- `realloc` packet populates `vaddr` but not `ovaddr`, despite struct support for previous address.
- `calloc` multiplies `size * esize` without overflow checks.

Study notes:
- Heap tracing is enabled only if params include `H:`; `H:o` means “on” without range parsing.
- Events are recorded after allocation/free with a timestamp captured before the real call for consistency.
- The module chains `__collector_module_init` to the next implementation via `dlsym(RTLD_NEXT, "__collector_module_init")`, implying stacked module initializers.

## `sources/binutils-gdb/gprofng/libcollector/hwprofile.c`
Purpose: Hardware-counter profiling module that configures HWC drivers, installs SIGEMT handling, and records overflow/sampling events.

Important symbols/configuration:
- Module wiring through `module_interface` and constructor-time registration `init_module()`.
- Mode/state machines:
  - `hwc_mode_t`: `HWCMODE_OFF`, `SUSPEND`, `ACTIVE`, `ABORT`
  - detach state `SD_OFF`, `SD_PENDING`, `SD_COMPLETE`
- HWC definition state:
  - `hwcdef_cnt`, `hwcdef_has_memspace`
  - `hwcdef_num_sampling_ctrdefs`, `hwcdef_num_overflow_ctrdefs`
  - `Hwcentry **hwcdef`
  - `cpcN_cpuver`
- Driver/TSD:
  - `hwcdrv_api_t *hwc_driver`
  - `hwprofile_tsd_key`, `hwprofile_tsd_sz`
- Signal handling:
  - `collector_sigemt_handler`
  - `collector_sigemt_sigaction`
  - saved `old_sigemt_handler`
- Dummy contexts:
  - `expr_dummy_uc`, `expr_out_of_range_uc`, `expr_frozen_uc`, `expr_nopc_uc`, `expr_lostcounts_uc`
  - initialized by `init_ucontexts()` for synthetic frame attribution.
- Logging/schema:
  - `hwclogwrite0()` logs packet format for `Hwcntr_packet` and optionally `MHwcntr_packet`.
  - `hwclogwrite()` logs each configured counter’s metadata.

Dependencies:
- HWC driver abstraction from `hwcdrv.h` and helper bindings like `__collector_hwcfuncs_bind_descriptor`.
- Collector signal wrappers from `dispatcher.c` (`__collector_sigaction`, `__collector_SIGDFL_handler`).
- `hwprofile.h` packet structs and arch-specific context macros.
- CollectorInterface for TSD, frame info, data record writes, and settings log.

Integration role:
- Supplies the hardware-counter backend consumed by the SIGPROF dispatcher and by per-thread setup in `dispatcher.c`.
- Records overflow samples and lost-sample events, converting driver reports into experiment packets.
- Handles fork-child detach semantics and async cleanup coordination.

Risks:
- Signal-handler path is complex and concurrency-sensitive; `nthreads_in_sighandler` exists but the visible code does not increment/decrement it here.
- `__collector_ext_hwc_check` is a stub in this file, so periodic integrity checking is presently absent in the visible implementation.
- Detach logic assumes `stop_data_collection()` runs before detach; violations are tolerated but logged as errors.
- Constructor-based registration plus dlsym guard means load ordering matters.

Study notes:
- Param parsing looks for `h:*` or `h:` segments in collector params and copies the definition string with `alloca`.
- The module distinguishes regular HWC packets from extended memory-space packets via `hwcdef_has_memspace`, but visible recording code only emits the base fields through `collector_record_counter_internal`.
- Linux-specific note: forwarded signals from debuggers are accepted when `si_code == SI_TKILL`.

## `sources/binutils-gdb/gprofng/libcollector/hwprofile.h`
Purpose: Define HWC packet layouts and architecture-specific macros for manipulating `ucontext_t` program-counter/frame-pointer/stack-pointer state.

Important symbols/configuration:
- `Hwcntr_packet`: base packet with `Common_packet`, `tag`, `interval`.
- `MHwcntr_packet`: extended packet adding data/instruction addresses, physical addresses, page sizes, lgroups, latency, data source.
- Architecture macros:
  - `CONTEXT_PC`, `CONTEXT_FP`, `CONTEXT_SP`
  - `SETFUNCTIONCONTEXT(ucp, funcp)`
- Supported arch branches in this file:
  - `ARCH(SPARC)`
  - `ARCH(Intel)` with `WSIZE(64|32)`
  - `ARCH(Aarch64)`
  - `ARCH(RISCV)`

Dependencies:
- `data_pckts.h`
- arch selection macros such as `ARCH()` and `WSIZE()` from broader build headers.

Integration role:
- ABI-facing definition of the hardware-counter data format written by `hwprofile.c`.
- Supplies the context fabrication macros used to create synthetic frames for special HWC events.

Risks:
- Correctness depends on exact register numbering/layout per architecture; this is highly ABI-sensitive.
- The AArch64 indices (`15`, `14`, `13`) and RISC-V use of `__gregs` assume specific libc/kernel `ucontext_t` layouts.

Study notes:
- This header is the key binary-format reference for HWC records in this subset.
- Extended packet fields imply support for memory-operation attribution even if not fully populated in the visible source.

## `sources/binutils-gdb/gprofng/libcollector/iolib.c`
Purpose: Low-level experiment data/log file writer using mmap-backed block/buffer management for binary packets and sequential text output.

Important symbols/configuration:
- I/O modes:
  - `IO_BLK`: concurrent block-based packet files
  - `IO_SEQ`: sequential block-based files
  - `IO_TXT`: sequential text files
- State constants: `ST_INIT`, `ST_FREE`, `ST_BUSY`
- Capacity constants: `NCHUNKS = 64`, `NBUFS = 64`
- Text-position packing macros:
  - `CUR_BUSY`, `CUR_INDX`, `CUR_FOFF`, `CUR_MAKE`
- Core structs:
  - `Buffer` for text mappings
  - `DataHandle` for file metadata, block state, mappings, current position
- Global state:
  - `data_hndls[PROFILE_DATAHNDL_MAX]`
  - `blksz`, `log2blksz`
  - experiment size accounting `size_limit`, `cur_size`
- Public entry points:
  - `__collector_create_handle`, `__collector_delete_handle`
  - `__collector_write_record`, `__collector_write_packet`, `__collector_write_string`
  - `__collector_set_size_limit`

Dependencies:
- Collector globals and helpers such as `__collector_exp_dir_name`, `__collector_log_write`, `__collector_pause_m`, `__collector_terminate_expt`, `__collector_gethrtime`, CAS primitives, memory/string wrappers.
- POSIX file, mmap, pthread cancellation, signal-mask APIs.

Integration role:
- Serves as the common persistence layer for profiler modules: heap data, HWC data, logs, maps, Java class output, etc.
- Handles both packetized binary streams and serialized textual logs without central locks, relying on atomic state and mmap remapping.

Risks:
- Considerable lock-free/shared-state complexity around chunk/buffer ownership, timeouts, and handle deletion.
- Uses `MAP_FIXED` remapping; misuse or corrupted virtual addresses would be catastrophic.
- `deleteHandle()` comments admit unsynchronized access can leave blocks undeleted.
- Text writes temporarily block all signals and disable thread cancellation, which can perturb target runtime behavior.

Study notes:
- `__collector_create_handle()` infers file mode from descriptor strings like `SP_HEAPTRACE_FILE`, `SP_HWCNTR_FILE`, `SP_LOG_FILE`.
- Binary packet writing shards by `tid % nflow` to reduce contention, then uses per-flow chunk/block rotation.
- Text writing is more specialized: it treats file position as a CAS-managed packed 64-bit state and writes through mmapped rotating buffers instead of direct `write()`.
