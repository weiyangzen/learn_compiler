## `sources/binutils-gdb/gprofng/libcollector/Makefile.am`
- Purpose: Automake source for building the `gprofng` collector shared modules in this subtree and installing a small public header surface.
- Important configuration: `CSOURCES` defines the main collector core object list; `pkglib_LTLIBRARIES` builds `libgp-collector.la`, `libgp-collectorAPI.la`, `libgp-heap.la`, `libgp-sync.la`, and `libgp-iotrace.la`.
- Compiler/link setup: `AM_CFLAGS` pulls in `GPROFNG_*` and `NOLTO_CFLAGS`; `AM_CPPFLAGS` adds local, `../common`, `../src`, and `../../include`; `AM_LDFLAGS` forces libtool module mode, no versioning, a linker version script, and explicit `-lrt`/`-ldl`.
- Dependencies/integration: `libgp-collector` also includes `$(jdk_inc)` and `-I../../bfd`, indicating Java profiling hooks and binutils/BFD coupling; `libgp-collectorAPI` links directly against `libc` and `dl`.
- ABI/tooling role: `myinclude_HEADERS` exports `collectorAPI.h`, `libcollector.h`, and `libfcollector.h`, so this file defines what gets installed for consumers.
- Risks/study notes: the custom `install-data-local` removes `.la` and `.a` artifacts for most plugin-style libraries after install, which matters for packaging/debugging; the comment about disguising `-lrt` shows link-order sensitivity is already a known issue.

## `sources/binutils-gdb/gprofng/libcollector/Makefile.in`
- Purpose: Generated Automake output corresponding to `Makefile.am`; this is the concrete build logic consumed by `make`.
- Important symbols/configuration: preserves the same library graph and flags as `Makefile.am`, but expands them into explicit compile/link rules, dependency includes, install/uninstall targets, and `lib-config.h` generation via `config.status`.
- Dependencies/integration: depends on top-level autotools inputs such as `configure`, `libtool`, `depcomp`, `install-sh`, `lib-config.h.in`, and multiple `../../config/*.m4` files through `am__configure_deps`.
- Build behavior: creates libtool `.la` modules under `$(libdir)/@PACKAGE@`, installs headers into `@includedir@`, emits `.Plo` depfiles, and includes standard dist/tag/cscope targets for the subtree.
- Binary/tooling relevance: explicit per-object rules for `libgp-collector` show the collector is compiled as one large shared module plus smaller trace plugins, which is useful when tracing symbol ownership.
- Risks/study notes: this file is generated and should not be edited by hand; for research, use it to see the exact command shape and config-header dependencies, but treat `Makefile.am` as the source of intent.

## `sources/binutils-gdb/gprofng/libcollector/aclocal.m4`
- Purpose: Generated Autoconf macro bundle for this subtree; it defines the local autotools behavior needed to regenerate `configure`/`Makefile.in`.
- Important content: includes standard Automake 1.15.1 / Autoconf 2.69 support macros for archiver probing, dependency tracking, maintainer mode, silent rules, install-strip behavior, tarball generation, and sanity checks.
- Dependencies/integration: ends with `m4_include(...)` of project-level macros from `../../config` plus libtool macro files, so this subtree inherits policy from the parent binutils/gprofng build system rather than defining it all locally.
- Configuration role: `AM_INIT_AUTOMAKE`, `_AM_DEPENDENCIES`, `AM_SILENT_RULES`, and `AM_PROG_AR` are the key macro families that explain how compiler depfiles, verbosity, and archive tooling are chosen.
- Risks/study notes: this is generated infrastructure, not domain logic; the useful research angle is which external `.m4` files are imported and which build assumptions are baked in, especially Autoconf/Automake version coupling.

## `sources/binutils-gdb/gprofng/libcollector/collector.c`
- Purpose: Core runtime for `libcollector`: constructor-driven startup, experiment open/close lifecycle, module registration, signal-based sampling/pause control, log writing, overview-data emission, and fork/exec child handling.
- Important symbols: `collector_interface` is the exported service table for dynamically loaded collector modules; `modules[]`, `modules_st[]`, and `modules_hndl[]` track registered modules; global experiment state is centered on `__collector_expstate`, `exp_open`, `__collector_exp_active`, `collector_paused`, `__collector_exp_dir_name`, and timing globals like `__collector_start_time`, `__collector_next_sample`, `__collector_terminate_time`.
- Parameter/config parsing: `__collector_open_experiment()` parses semicolon-delimited `key:param;` descriptors. Visible keys include `g` sample signal, `d` pause signal, `H`/`s`/`i` lazy-load heap/sync/iotrace modules, `F` line-following/interposition setup, `a` archive mode, `t` duration, `S` sample interval, `L` size limit, `P` project home, `h`/`p` filesystem-sensitive modes, and `Y` user signal action.
- Dependencies/integration: heavily depends on collector subsystems provided elsewhere via externs: mmap/line/unwind/dispatcher interposition, TSD, heap management, XML formatting, packet writing, Java profiling, and utility wrappers under `CALL_UTIL`. It also integrates with the install-time plugins by `dlopen("libgp-heap.so")`, `libgp-sync.so`, and `libgp-iotrace.so`.
- Data/output role: writes XML-like experiment log records through `__collector_log_write()`, metadata XML per module through `__collector_writeMetaData()`, structured data packets through module handles, and a binary overview stream via `ovw_write()` using a local `prusage_t` filled from `getrusage()`.
- Process model: constructor `collector_init()` auto-opens an experiment from environment, destructor `collector_fini()` closes it, `_exit`/`_Exit` are interposed on non-SPARC builds, and fork/exec descendants are handled through lineage directory naming like `_xN.er` plus `__collector_clean_state()`, suspend/resume helpers, and `collector_tail_init()`.
- Risks: the file is highly stateful and signal-heavy. Handlers call into complex logic, mutexes, allocation, and logging, which is risky in async-signal contexts. Several comments admit “hack” behavior around `exp_open` during suspend/fork. Linux-specific assumptions are visible (`/proc/self/cmdline`, `/proc/cpuinfo`, `/proc/self/cwd`, `libc.so.6`, `vfork`, `waitpid`).
- Concrete code risk worth studying: `__collector_log_write()` does `bufptr[newlen + 1] = 0`, which is one byte past the usual string terminator position and is suspicious for stack/heap overrun. The function also aborts if a large message is truncated and heap allocation fails.
- Study notes: if tracing control flow, start with `collector_init()` -> `__collector_open_experiment()` -> module `openExperiment/startDataCollection`; for shutdown, follow `__collector_close_experiment()` and the archive-launch branch.

## `sources/binutils-gdb/gprofng/libcollector/collector.h`
- Purpose: Internal header defining collector-wide APIs, extern globals, debug macros, symbol-versioning helpers, and integration points used across libcollector components.
- Important symbols/configuration: `GETRELTIME()`, `CALL_REAL`, `NULL_PTR`, `SYS_LIBC_NAME`, and `DCL_FUNC_VER` support time-relative logging and symbol-versioned libc interposition. `sp_state_t` declares the experiment lifecycle states.
- Dependencies/integration: pulls in `gp-defs.h`, `data_pckts.h`, `libcol_util.h`, and `collector_module.h`, then declares a large extern surface for mmap, line tracing, unwind, dispatcher, TSD, hardware counters, stack tracing, Java attach, and experiment lifecycle functions.
- ABI/tooling role: this is the main contract tying `collector.c` to the rest of libcollector; many functions are marked “will not be exported,” so it serves as an internal ABI map more than a public header.
- Debugging configuration: declares `__collector_dlog`, trace-level enums `DBG_LT0..DBG_LT4`, feature flags like `SP_DUMP_TIME` and `SP_DUMP_UNWIND`, and the `Tprintf/TprintfT` macro family gated by `DEBUG`.
- Risks/study notes: heavy use of global externs and function pointers means initialization order matters. The musl/non-musl split around `dlvsym` and `DCL_FUNC_VER` shows portability-sensitive interposition behavior concentrated here.

## `sources/binutils-gdb/gprofng/libcollector/collectorAPI.c`
- Purpose: Thin C/Fortran-facing API shim that forwards user calls into a loaded `libcollector` instance if present.
- Important symbols: lazily initialized function pointers `__real_collector_sample`, `__real_collector_pause`, `__real_collector_resume`, `__real_collector_terminate_expt`, `__real_collector_func_load`, and `__real_collector_func_unload`; `collectorAPI_initAPI()` resolves them with `dlopen(..., RTLD_NOLOAD)` and `dlsym`.
- Dependencies/integration: depends on `collectorAPI.h`, `gp-defs.h`, and `gp-experiment.h`; prefers an already loaded `SP_LIBCOLLECTOR_NAME`, otherwise falls back to `RTLD_DEFAULT`.
- Integration role: provides stable entrypoints `collector_pause`, `collector_resume`, `collector_sample`, `collector_terminate_expt`, `collector_func_load`, `collector_func_unload`, plus underscore-suffixed Fortran wrappers.
- Behavior notes: constructor `collectorAPI_init()` eagerly initializes the function table, but each call also uses `INIT_API`/`CALL_IF_REAL` for safety. If `libcollector` is absent, calls become no-ops.
- Risks/study notes: the Fortran wrapper copies sample names into a fixed 256-byte buffer and truncates silently. No locking protects `init_API` or pointer initialization, so this is minimal and likely assumes benign repeated initialization.
