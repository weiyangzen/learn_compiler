# Research: sources/binutils-gdb/gdb/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/configure`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/configure/chunk-a30c6b8a95f1-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gdb/configure/chunk-a30c6b8a95f1-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gdb/configure/chunk-a30c6b8a95f1-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/gdb/configure/chunk-a30c6b8a95f1-00004-of-00005_research.md` |
| 5 | 1048576-1064757 | `Docs/researches/chunks/sources/binutils-gdb/gdb/configure/chunk-a30c6b8a95f1-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a30c6b8a95f1-00001-of-00005`

## `sources/binutils-gdb/gdb/configure`

Purpose: visible portion of GDB’s generated `configure` script (`GNU Autoconf 2.69`) that bootstraps a portable build. It normalizes shell behavior, parses user options, probes host/build/target/toolchain capabilities, emits `confdefs.h` defines, and sets up Automake/Libtool variables before later Makefile/config-status generation.

Important symbols/configuration:
- Core shell helpers: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_append`, `as_fn_arith`, `as_fn_error`.
- Autoconf probe helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_try_cpp`, C++ equivalents, and header/type/decl/member/function check wrappers.
- Build metadata and substitution lists: large `ac_subst_vars`, `ac_user_opts`, `ac_precious_vars`, `ac_subdirs_all='testsuite gdbtk'`.
- User-visible options in this chunk include major GDB toggles such as `--enable-plugins`, `--enable-gdb-dwarf-support`, `--with-python`, `--with-guile`, `--with-debuginfod`, `--with-expat`, `--with-lzma`, `--with-zstd`, `--enable-sim`, `--enable-libbacktrace`, `--enable-libctf`, `--enable-unit-tests`.
- Configuration outputs started here: `config.h:config.in`, `confdefs.h`, `config.log`, cached `ac_cv_*` results, and many substituted tool/library variables (`CC`, `CXX`, `LD`, `NM`, `OBJDUMP`, `AR`, `RANLIB`, `LLVM_CONFIG`, `DSYMUTIL`, etc.).

Dependencies and probes visible here:
- Shell/tool dependencies: `sh`, `sed`, `grep`/`egrep`/`fgrep`, `expr`, `basename`, `dirname`, `mkdir`, `ln`, `cp`, `rm`, `awk`.
- Compiler/toolchain discovery: C/C++ compilers, preprocessor, linker, `nm`, `objdump`, `strip`, `ranlib`, `ar`, `llvm-config`, Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`).
- Build triplet machinery: `config.guess`, `config.sub`, `install-sh`.
- Platform/library feature checks: headers like `dlfcn.h`, `windows.h`, `minix/config.h`; library search for `dlsym`; large-file feature macros; libtool platform/linker behavior; Clang/LTO plugin discovery (`LLVMgold.so`, `liblto_plugin.so` family).

Integration role:
- This script is the top-level gatekeeper between the source tree and the generated build system for GDB.
- It decides canonical `build/host/target`, detects cross-compilation, configures plugin support, large-file policy, and libtool archive/shared-library mechanics, then feeds those results into later `config.status`/Makefile generation.
- It also coordinates subdirectories (`testsuite`, `gdbtk`) and exposes many package/library knobs that downstream make fragments rely on.

Risks and sharp edges:
- Generated file: manual edits are brittle and usually should be made in `configure.ac`/m4 inputs instead.
- Strong environment sensitivity: cached `ac_cv_*` values and “precious” vars can invalidate subsequent runs; script explicitly errors on changed cached env.
- Cross-build complexity: many fallback paths warn when using unprefixed tools; misdetected `cross_compiling`, `LD`, `NM`, or plugin-capable `AR/RANLIB` can skew the build.
- Platform-specific policy is embedded inline, e.g. Solaris large-file vs procfs compatibility and Darwin linker/tool behavior; these conditionals are high regression risk.
- Plugin support is contingent on `dlopen`-style host capability and working `dlsym`; LTO plugin injection into `AR`/`RANLIB` is fragile across toolchains.

Study notes:
- The file is best read as layered phases: shell normalization -> option parsing -> cache/site loading -> compiler/tool discovery -> host/target canonicalization -> feature probes -> libtool setup.
- The long `ac_subst_vars`/`ac_user_opts` lists are a compact index of what the build system cares about.
- The visible chunk ends in the middle of libtool’s compiler capability checks (`-c -o` support), so later shared-library/link-mode decisions are not shown here.

### Chunk 2: `chunk-a30c6b8a95f1-00002-of-00005`

## `sources/binutils-gdb/gdb/configure` (chunk)
Purpose: this chunk is the libtool/autoconf-heavy middle of `configure`, where GDB’s build decides how to compile PIC objects, create shared libraries, hardcode runtime paths, support `dlopen`, and generate the temporary `config.lt`/final libtool configuration. It then transitions into C++-specific linker/libtool setup and starts a required C++17 feature probe.

Important symbols/configuration:
- `lt_cv_prog_compiler_c_o`, `lt_cv_prog_compiler_c_o_CXX`: cache whether C/C++ compilers support `-c -o`; if not, `need_locks=warn` and parallel `make -j` may be unsafe.
- Shared-library knobs: `ld_shlibs`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `link_all_deplibs`, `allow_undefined_flag`, `no_undefined_flag`, `whole_archive_flag_spec`.
- Platform selection is dominated by large `case $host_os in ... )` blocks for GNU ld vs native ld, with separate C and C++ branches. Linux, Solaris, AIX, Darwin, HP-UX, Cygwin/MinGW, BSDs, Interix, IRIX, etc. each get distinct linker recipes.
- Dynamic loading probes: `lt_cv_dlopen`, `lt_cv_dlopen_libs`, `lt_cv_dlopen_self`, `lt_cv_dlopen_self_static`; detects `dlopen`, `shl_load`, `dld_link`, and whether executables can open themselves.
- C++ tag state mirrors the C state with `*_CXX` variables: `archive_cmds_CXX`, `hardcode_action_CXX`, `lt_prog_compiler_pic_CXX`, `lt_prog_compiler_static_CXX`, `export_symbols_cmds_CXX`, etc.
- Generated outputs: `CONFIG_LT=./config.lt`, then the final libtool script (`$ofile`) embedding both default and `CXX` tag configuration.
- Toolchain standard gate: `CXX_DIALECT` is prepared after a large `ax_cv_cxx_compile_cxx17` feature test, showing GDB requires C++17. This chunk ends mid-test.

Dependencies visible here:
- Shell tooling: `sed`, `grep`, `egrep`, `awk`, `diff`, `expr`, `tr`, `sort`, `uniq`, `cp`, `rm`, `mkdir`, `ln`, `chmod`, `rmdir`.
- Binary/build tools: `CC`, `CXX`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`, `dump`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`.
- Autoconf helper functions/macros: `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, cache vars like `ac_cv_*`, `lt_cv_*`.

Integration role:
- This is the bridge between generic configure detection and the concrete libtool/runtime-linker policy the rest of the build will consume.
- The emitted `config.lt` and final libtool script capture all resolved linker/compiler behavior, so later Makefile rules can link libraries/modules consistently across hosts.
- The C++ section matters operationally because modern GDB code is C++ and the script explicitly selects linker/PIC behavior for the `CXX` libtool tag before enforcing C++17 capability.

Risks:
- Very high platform complexity: behavior depends on fragile parsing of compiler/linker banner text (`$LD -v`, `$CC -V`, `--help`, `-print-search-dirs`, `dump -H`, `objdump -p`).
- Cross-compiling can degrade results to `cross`/`unknown`, especially for self-`dlopen` tests that need execution.
- The same `-c -o` probe appears duplicated in both C and C++ paths; any regeneration drift or manual patching could easily desynchronize mirrored logic.
- Runtime-path logic is security- and packaging-sensitive (`RUNPATH`, hardcoding, `LD_LIBRARY_PATH`/platform equivalents); a wrong branch can silently change produced binaries.
- `config.lt` generation is dense and escape-heavy; edits here are error-prone because values are re-quoted multiple times before being embedded.

Study notes:
- Read this chunk as generated code, not hand-written shell; the structure reflects libtool/autoconf macros expanded inline.
- The main conceptual split is: C libtool setup -> generic runtime loader detection -> C++ preprocessor/linker/libtool setup -> libtool file generation -> C++17 feature check.
- When debugging a platform-specific link failure, the high-value variables to trace are `with_gnu_ld`, `archive_cmds(_CXX)`, `hardcode_libdir_flag_spec(_CXX)`, `shlibpath_overrides_runpath`, `dynamic_linker`, and `lt_prog_compiler_pic_CXX`.
- Because the chunk is partial and ends inside the C++17 probe, conclusions about final `CXX_DIALECT` selection or later configure decisions should be deferred until the remaining chunks are visible.

### Chunk 3: `chunk-a30c6b8a95f1-00003-of-00005`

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

### Chunk 4: `chunk-a30c6b8a95f1-00004-of-00005`

## `sources/binutils-gdb/gdb/configure` (chunk)

Purpose: this chunk is the main feature-detection and build-shaping part of GDB’s generated `configure` script. It probes host libraries, headers, compiler/runtime behavior, and optional subsystems, then emits `confdefs.h` macros plus make/config substitutions such as `CONFIG_OBS`, `CONFIG_SRCS`, `LIBS`, `CPPFLAGS`, and `ac_config_files`.

Important symbols/configuration:
- Character-set support:
  - Validates `iconv` beyond linkability, including platform bug probes, then defines `HAVE_ICONV`, `ICONV_CONST`, `ICONV_BIN`, `ICONV_BIN_RELOCATABLE`.
- TUI / terminal stack:
  - Searches for `waddstr` and `tgetent`, sets `HAVE_LIBCURSES`, may append `stub-termcap.o`, and gates `enable_tui`.
- Readline:
  - `--with-system-readline` requires `readline/readline.h` and `RL_VERSION_MAJOR >= 7`; otherwise uses in-tree readline variables like `READLINE`, `READLINE_CFLAGS`.
- JIT reader:
  - Computes integer type sizes to choose `TARGET_PTR`, then registers `jit-reader.h:jit-reader.in`.
  - Defines relocatable `JIT_READER_DIR`.
- Optional language / parser support:
  - Expat: builds `LIBEXPAT` / `INCEXPAT`, defines `HAVE_LIBEXPAT`, `HAVE_XML_STOPPARSER`.
  - Python: resolves interpreter or prefix, runs `python/python-config.py`, defines `HAVE_PYTHON`, `WITH_PYTHON_PATH`, `WITH_PYTHON_LIBDIR`, `Py_LIMITED_API` when enabled.
  - Guile: uses `pkg-config`, `guild`, and `support.scm` compile test; defines `HAVE_GUILE`.
- Optional tooling/features:
  - `HAVE_COMPILE` for compile support, `HAVE_SOURCE_HIGHLIGHT`, `HAVE_LIBLZMA`, `HAVE_LIBBACKTRACE`, `ENABLE_LIBCTF`, `GDB_SELF_TEST`.
- ABI/platform feature macros:
  - `PTRACE_TYPE_RET`, `PTRACE_TYPE_ARG{1,3,4,5}`, `SETPGRP_VOID`, `WORDS_BIGENDIAN`, `PRINTF_HAS_DECFLOAT`, `PRINTF_HAS_LONG_DOUBLE`, `SCANF_HAS_LONG_DOUBLE`, `HAVE_ELF`, `WITH_PPC_SIM`, `GDB_HOST_*_FORMAT`, `GDBINIT`, `GDBEARLYINIT`, `TARGET_SYSTEM_ROOT`, `SYSTEM_GDBINIT*`.

Dependencies visible in this chunk:
- System libs/APIs: `iconv`, curses/ncurses, termcap/tinfo, `dlopen`/`libdl`, `termios`, `ptrace`, `execinfo`, X11.
- Optional third-party/runtime deps: Expat, Python 3.4+ for embedding, Python 3.14+ for limited API mode, Guile (`guile-3.0`/`2.2`), source-highlight via `pkg-config`, liblzma, Tcl/Tk for gdbtk.
- In-tree dependencies and generated artifacts: `python/python-config.py`, `guile/lib/gdb/support.scm`, `jit-reader.in`, `proc-service.list`, `configure.nat`, `gcore-1.in`, `gstack-1.in`, `contrib/gdb-add-index.sh`, `../libbacktrace`, `../libctf`, BFD headers/libraries.

Integration role:
- This chunk decides which GDB subsystems are compiled by mutating `CONFIG_OBS`, `CONFIG_SRCS`, `CONFIG_DEPS`, `CONFIG_INSTALL`, `ENABLE_CFLAGS`, and format-specific source lists.
- It bridges host capability detection to downstream C/C++ compilation through `confdefs.h`, especially for portability-sensitive code paths like ptrace ABI, endian handling, terminal I/O, Python/Guile embedding, and supported binary file formats.
- It also prepares `config.status` generation and the eventual output files/links used by the build.

Risks:
- This is generated Autoconf shell; edits here are fragile and likely belong in `configure.ac`/m4 inputs instead.
- Many checks are runtime `try_run`; cross-compiling forces fallbacks that may disable features or choose conservative defaults.
- Python/Guile/Tcl/Tk detection has many path-sensitive branches and can fail due to mismatched host/build interpreters or config scripts.
- Source-highlight explicitly guards against libstdc++ dual-ABI mismatch; similar ABI drift risks exist for other optional shared libs.
- BFD feature probing temporarily rewrites `CC`, `CFLAGS`, `LDFLAGS`, and `LIBS`; local environment contamination or unexpected user flags can affect outcomes.
- The chunk contains duplicated generic library-discovery logic for expat/lzma, which is hard to audit manually.

Study notes:
- Read this as generated control flow, not hand-maintained logic. The high-value outputs are the macros and build variables it emits.
- The most GDB-specific probes here are for ptrace signature discovery, JIT reader type sizing, Python/Guile embedding, BFD ELF/Mach-O support, simulator gating, and debug-format-related optional libs.
- For repository research, map any `HAVE_*`/`WITH_*`/`PTRACE_TYPE_*` macro you encounter in C/C++ sources back to this configure logic.

### Chunk 5: `chunk-a30c6b8a95f1-00005-of-00005`

## `sources/binutils-gdb/gdb/configure`

- Purpose: This chunk is the tail end of GDB’s generated `configure` script. It finalizes libtool C++ linker/compiler settings, emits `config.status` behavior for a few tagged outputs, runs `config.status`, and then recursively configures subdirectories.

- Important symbols/configuration: The `lt_*_CXX` assignments populate libtool’s C++ tag state, including `CC`, `with_gcc`, `wl`, `pic_flag`, `link_static_flag`, `archive_cmds`, `module_cmds`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_*`, `compiler_lib_search_dirs`, and dependency object lists like `predep_objects`/`postdep_objects`. These are the concrete per-compiler/per-linker settings that later drive shared library and module link behavior.

- Important control flow: The `case` on config tags handles `"depdir":C` via `mkinstalldirs`, `"default-1":C` by iterating `CONFIG_FILES`, and `"nm.h":L` by touching `stamp-nmh`. The `"default-1":C` path has special logic for `*/Makefile.in` under PO directories: it derives `top_srcdir`, builds `POTFILES`, resolves `ALL_LINGUAS`, computes `POFILES`/`GMOFILES`/`CATALOGS`, and synthesizes a localized `Makefile` from `Makefile.in`, `POTFILES`, `Makevars`, and optional `Rules-*` fragments.

- Dependencies: Visible external tools are standard shell utilities and Autotools helpers: `$SHELL`, `sed`, `cat`, `rm`, `pwd`, `$ac_aux_dir/mkinstalldirs`, `config.status`, and subordinate `configure`/`configure.gnu` scripts. The PO path also depends on gettext-style inputs like `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`.

- Integration role: This is the handoff point from configure-time detection to generated build artifacts. It closes/reopens `config.log` around `config.status` for DOS compatibility, then builds `ac_sub_configure_args` by filtering inherited arguments, prepends `--prefix` and `--disable-option-checking`, and recurses through `$subdirs` with the adjusted `--cache-file` and `--srcdir`. It is effectively the bridge between top-level configuration and per-subdirectory configuration.

- Risks: This is generated Autoconf/libtool shell, so manual edits here are fragile and likely overwritten by regenerating from `configure.ac`/m4 sources. The `eval`-based subconfigure invocation and shell quoting are portability-sensitive. The `desiredlang` prefix match (`"$presentlang"*`) can intentionally treat variants as fallbacks, but that behavior is easy to misread. Subdir argument filtering is conservative, so behavior depends heavily on how earlier configure stages constructed `ac_configure_args`, `prefix`, `cache_file`, and `subdirs`.

- Study notes: If behavior here matters, the real source of truth is upstream `configure.ac` plus libtool/autoconf macros that emitted the `lt_*_CXX` variables and `config.status` cases. For build/link analysis, track where `archive_cmds`, `hardcode_libdir_flag_spec`, and `allow_undefined_flag` are consumed in generated libtool scripts. For i18n/build generation, the PO-directory `Makefile` synthesis is the key path worth comparing against `po/Makefile.in.in`-style conventions.
