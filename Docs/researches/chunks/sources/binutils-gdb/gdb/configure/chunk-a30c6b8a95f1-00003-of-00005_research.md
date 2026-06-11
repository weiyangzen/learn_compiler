## `sources/binutils-gdb/gdb/configure`

This chunk is generated Autoconf shell logic for GDB’s configure phase. Its job is to probe toolchain capabilities, locate optional system libraries/tools, derive preprocessor defines for `confdefs.h`, and assemble linker/include flags that later drive `config.status`, Makefiles, and conditional compilation.

**Purpose and major areas**
- Verifies C++ dialect support, especially C++17, by compiling embedded feature-test programs. It first tries the current compiler mode, then iterates `-std=gnu++17`, `-std=c++17`, vendor/MSVC variants, and sets `CXX_DIALECT`, `HAVE_CXX17`, and updates `CXX`/`CXXCPP` on success.
- Performs platform capability checks for types, headers, functions, and runtime behavior: `size_t`, `pid_t`, `alloca`, `mmap`, `fork`/`vfork`, `socketpair`, `nl_langinfo(CODESET)`, `sigsetjmp`, procfs types, `printf` long long support, etc.
- Resolves linker and rpath behavior through `ld` detection, GNU ld checks, and `config.rpath`, then uses those results when constructing library flags for optional dependencies.
- Detects threading support in two layers: POSIX threads (`AX_PTHREAD`-style logic with `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`) and then `std::thread`, defining `CXX_STD_THREAD` only if both compile environment and C++ library are workable.
- Handles optional feature libraries: Intel PT/libipt, xxHash, iconv/libintl/gettext/NLS, amd-dbgapi, debuginfod, libunwind-ia64, zstd, libatomic, libm.
- Computes install/runtime path constants such as `DEBUGDIR`, `BINDIR`, `GDB_DATADIR`, `AUTO_LOAD_DIR`, `AUTO_LOAD_SAFE_PATH`, and relocatability flags.
- Loads target-specific build settings through sourced scripts like `configure.host`, `configure.tgt`, and `../bfd/config.bfd`, and accumulates `TARGET_OBS`, DWARF support, native gcore capability, default BFD arch/vector, and AMD GPU target support.

**Important symbols and configuration knobs**
- Toolchain/dialect:
  - `HAVE_CXX17`, `CXX_DIALECT`, `CXX_STD_THREAD`
  - `ax_cv_cxx_compile_cxx17*` cache vars
- Threading:
  - `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`
  - `HAVE_PTHREAD_PRIO_INHERIT`, `PTHREAD_CREATE_JOINABLE`
- Feature/library toggles:
  - `with_intel_pt`, `HAVE_LIBIPT`, `LIBIPT`, `LTLIBIPT`, `INCIPT`
  - `with_xxhash`, `HAVE_LIBXXHASH`, `LIBXXHASH`
  - `with_debuginfod`, `HAVE_LIBDEBUGINFOD`, `HAVE_LIBDEBUGINFOD_FIND_SECTION`
  - `with_libunwind_ia64`, `HAVE_LIBUNWIND_IA64_H`
  - `with_zstd`, `HAVE_ZSTD`
  - `with_amd_dbgapi`, `HAVE_AMD_DBGAPI`, `AMD_DBGAPI_CFLAGS`, `AMD_DBGAPI_LIBS`
- Build/path defines:
  - `DEBUGDIR`, `DEBUGDIR_RELOCATABLE`
  - `BINDIR`
  - `GDB_DATADIR`, `GDB_DATADIR_RELOCATABLE`
  - `AUTO_LOAD_DIR`, `AUTO_LOAD_SAFE_PATH`
  - `ENABLE_TARGETS`, `DWARF_FORMAT_AVAILABLE`
  - `DEFAULT_BFD_ARCH`, `DEFAULT_BFD_VEC`
  - `PKGVERSION`, `REPORT_BUGS_TO`
- Platform capability defines emitted here include examples like:
  - `HAVE_MMAP`, `HAVE_WORKING_FORK`, `HAVE_WORKING_VFORK`
  - `HAVE_LANGINFO_CODESET`, `HAVE_SIGSETJMP`
  - `PRINTF_HAS_LONG_LONG`
  - procfs type defines such as `HAVE_GREGSET_T`, `HAVE_PRGREGSET_T`, etc.

**Dependencies visible in this chunk**
- Build scripts and sourced helpers:
  - `config.rpath`
  - `../bfd/development.sh`
  - `configure.host`
  - `configure.tgt`
  - `../bfd/config.bfd`
  - `depcomp`
- External tools:
  - compiler/linker toolchain, `pkg-config`, `make`, `install`, `msgfmt`, `xgettext`, `msgmerge`, `makeinfo`, `awk`, `ranlib`, `yacc`, `ar`, `dlltool`, `windres`, `mig`
- External libraries/APIs:
  - pthreads, `std::thread`
  - `libipt` / `intel-pt.h`
  - `xxhash`
  - `iconv`, `libintl`, gettext/NLS tools
  - `amd-dbgapi >= 0.75.0`
  - `libdebuginfod >= 0.179` and `>= 0.188`
  - `libzstd >= 1.4.0`
  - `libatomic`, `libm`
  - OS/platform headers like `linux/perf_event.h`, `sys/procfs.h`, `libunwind-ia64.h`

**Integration role**
- This configure fragment is the boundary between the host environment and GDB’s conditional build. It decides which source files, object lists, defines, include paths, and link flags are safe to use.
- It directly influences later compilation of target backends and optional subsystems such as Intel PT tracing, debuginfod downloads, AMD GPU debugging, compression support, localization, TUI-related dependencies, and thread-aware internals.
- The sourcing of `configure.host`, `configure.tgt`, and BFD config files shows that GDB’s final build graph is partly data-driven by per-host/per-target shell fragments, not just by this generated script.

**Risks and maintenance notes**
- This is generated code with heavy macro expansion and repeated blocks. Manual edits here are fragile and likely belong in `configure.ac` or upstream Autoconf macros instead.
- Many checks use compile-or-run tests. Cross-compilation paths sometimes guess results (`fork`, `vfork`, iconv behavior), so feature decisions may be less reliable on non-native builds.
- Optional library resolution is complex and stateful: variables like `CPPFLAGS`, `LIBS`, `LDFLAGS`, rpath lists, and `additional_*dir` are repeatedly mutated/restored. Regressions here can silently change link order or runtime search paths.
- Version-gated feature checks matter:
  - debuginfod has split capability levels (`0.179` vs `0.188`)
  - amd-dbgapi requires a minimum pkg-config versioned package
  - Intel PT requires both recent `linux/perf_event.h` and usable `libipt`
- Path constants such as `AUTO_LOAD_SAFE_PATH` and relocatable debug/data dirs are security- and packaging-relevant. Misconfiguration changes where GDB auto-loads scripts from and how installed binaries locate resources.
- The chunk ends inside another iconv test block, so this is only a partial view; any conclusions about final NLS/iconv outcomes beyond the visible logic should be treated as incomplete.

**Study notes**
- The long embedded C/C++ snippets are feature probes, not product logic. Read them as “what assumption is GDB validating?” rather than as reusable implementation.
- Repeated library-search scaffolding (`LIB*`, `LTLIB*`, `INC*`, rpath handling) is a generic Autoconf pattern reused for `libipt`, `xxhash`, `iconv`, and `libintl`.
- The best high-signal outputs of this chunk are the defines and accumulated variables it produces, because those are what later source and Makefile logic consume.
