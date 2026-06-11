## `sources/lttng-tools/m4/ax_c___attribute__.m4`
Purpose: generic Autoconf probe for compiler `__attribute__` support. Symbols/config: defines `AX_C___ATTRIBUTE__`, caches `ax_cv___attribute__`, emits `HAVE___ATTRIBUTE__`. Depends on `AC_COMPILE_IFELSE` and a tiny C program using `__attribute__((unused))`. Integration role: lets later C/C++ code guard GCC/Clang-style attributes. Risks/study notes: probe is compile-only, not feature-specific beyond basic syntax, so newer attribute forms may still need separate checks.

## `sources/lttng-tools/m4/ax_check_class.m4`
Purpose: checks whether a Java class is resolvable on the configured classpath. Symbols/config: `AX_CHECK_CLASS`, alias `AC_CHECK_CLASS`, dynamic cache variables `ac_cv_class_*`, `HAVE_*`, `HAVE_LAST_CLASS`. Depends on `AX_PROG_JAVA` and `AX_TRY_COMPILE_JAVA`. Integration role: feature-gates Java-dependent build steps. Risks/study notes: heavily depends on `CLASSPATH`; uses `eval` and dynamic shell variable construction, which is hard to audit and easy to break.

## `sources/lttng-tools/m4/ax_check_classpath.m4`
Purpose: emits a diagnostic about `CLASSPATH`. Symbols/config: `AX_CHECK_CLASSPATH`, alias `AC_CHECK_CLASSPATH`. Depends only on shell env state. Integration role: user-facing configure help for Java macro set. Risks/study notes: informational only; does not validate paths or classes.

## `sources/lttng-tools/m4/ax_check_compile_flag.m4`
Purpose: checks whether the current language compiler accepts a compile flag. Symbols/config: `AX_CHECK_COMPILE_FLAG`, cached `ax_cv_check_*flags_*`, temporary `_AC_LANG_PREFIX[]FLAGS`, optional `-Werror` for GNU compilers. Depends on Autoconf 2.64+, current language context, and compile test input. Integration role: central flag capability probe for warning/optimization/hardening flags. Risks/study notes: treats warnings as errors only for GNU-family toolchains; cache key includes raw flag text, so odd characters can complicate debugging.

## `sources/lttng-tools/m4/ax_check_gnu_make.m4`
Purpose: finds a GNU `make` implementation and exposes makefile conditionals. Symbols/config: `_cv_gnu_make_command`, `ax_cv_gnu_make_command`, `ax_check_gnu_make_version`, `ifGNUmake`, `ifnGNUmake`. Depends on `AC_PROG_AWK`, shell loop over `MAKE/make/gmake/gnumake`, and `make --version`. Integration role: enables GNU-make-only rules in generated makefiles. Risks/study notes: version extraction assumes the last whitespace field is the version; behavior depends on vendor `make --version` output format.

## `sources/lttng-tools/m4/ax_check_link_flag.m4`
Purpose: link-time analogue of `AX_CHECK_COMPILE_FLAG`. Symbols/config: `AX_CHECK_LINK_FLAG`, cache `ax_cv_check_ldflags_*`, temporary `LDFLAGS` augmentation. Depends on `AC_LINK_IFELSE` and current language. Integration role: gates linker flags like `-Wl,...` or platform-specific link options. Risks/study notes: compile/link success does not guarantee runtime correctness; cache key again embeds raw flag text.

## `sources/lttng-tools/m4/ax_check_rqrd_class.m4`
Purpose: required-class wrapper that aborts configure if a Java class is missing. Symbols/config: `AX_CHECK_RQRD_CLASS`, alias `AC_CHECK_RQRD_CLASS`, `HAVE_LAST_CLASS`. Depends on `AC_CHECK_CLASS`/`AX_CHECK_CLASS`. Integration role: hard dependency enforcement for Java-based build/runtime pieces. Risks/study notes: failure quality is only as good as `CLASSPATH` and the lower-level compile test.

## `sources/lttng-tools/m4/ax_code_coverage.m4`
Purpose: full coverage feature toggle plus Automake rule injection for `gcov/lcov/genhtml`. Symbols/config: `AX_CODE_COVERAGE`, `_AX_CODE_COVERAGE_ENABLED`, many `CODE_COVERAGE_*` vars, `GCOV`, `LCOV`, `GENHTML`, `CODE_COVERAGE_ENABLED`. Depends on GNU make, GCC, `AX_ADD_AM_MACRO_STATIC`, and external coverage tools. Integration role: adds `check-code-coverage`/cleanup/report targets and per-target coverage flags. Risks/study notes: explicitly incompatible with non-GCC toolchains, forces `-O0 -g -fprofile-arcs -ftest-coverage`, and injects substantial Automake logic that affects top-level build behavior.

## `sources/lttng-tools/m4/ax_compare_version.m4`
Purpose: compares dotted version strings in configure logic. Symbols/config: `AX_COMPARE_VERSION`, shell vars `A`, `B`, `ax_compare_version`. Depends on `AC_PROG_AWK`, `sed`, `sort`, and M4-time operator selection. Integration role: reusable version gate used by tool-version probes. Risks/study notes: normalizes by zero-padding numeric chunks to 4 digits, so unusual version schemes may compare unexpectedly; error handling is warnings, not hard failure.

## `sources/lttng-tools/m4/ax_config_feature.m4`
Purpose: thin feature-toggle wrapper around `AC_ARG_ENABLE` plus `AC_DEFINE`. Symbols/config: `AX_CONFIG_FEATURE` and helper macros for verbosity/defaults/manual enable-disable. Depends on shell variables named from feature names. Integration role: standardizes configure feature switches and corresponding C preprocessor defines. Risks/study notes: default-enabled/default-disabled helpers rely on `FEATURE` m4 context and are easy to misuse; `AC_DEFINE([$3])` has no explicit value argument, relying on default `1`.

## `sources/lttng-tools/m4/ax_cxx_compile_stdcxx.m4`
Purpose: negotiates C++ standard support and updates `CXX`/`CXXCPP` accordingly. Symbols/config: `AX_CXX_COMPILE_STDCXX`, `HAVE_CXX11/14/17/20/23`, many large embedded test bodies. Depends on C++ compiler behavior across GNU, HP, Cray, and MSVC-style switches. Integration role: foundational toolchain gate for C++ code in this tree. Risks/study notes: compile probes are intentionally broad but still test only baseline language features; changing compiler flags in `CXX` at configure time can affect downstream feature detection order.

## `sources/lttng-tools/m4/ax_define_dir.m4`
Purpose: expands install directory variables and exposes them as substitutions and C defines. Symbols/config: `AX_DEFINE_DIR`, alias `AC_DEFINE_DIR`. Depends on `prefix`, `exec_prefix`, and double `eval` expansion. Integration role: older pattern for embedding configured install paths into code/build artifacts. Risks/study notes: explicitly marked obsolete by upstream; compile-time directory defines can diverge from runtime relocations.

## `sources/lttng-tools/m4/ax_file_escapes.m4`
Purpose: seeds shell variables containing escaped characters for file/template processing. Symbols/config: `AX_DOLLAR`, `AX_SRB`, `AX_SLB`, `AX_BS`, `AX_DQ`. Depends only on shell assignment. Integration role: helper for macros/templates needing literal escape sequences. Risks/study notes: tiny and generic; usefulness depends entirely on consuming macros not shown here.

## `sources/lttng-tools/m4/ax_have_epoll.m4`
Purpose: probes Linux `epoll` and `epoll_pwait` availability with both headers and link checks. Symbols/config: `AX_HAVE_EPOLL`, `AX_HAVE_EPOLL_PWAIT`, cached `ax_cv_have_epoll*`. Depends on `<sys/epoll.h>`, optional `<linux/version.h>`, and successful link of syscalls/stubs. Integration role: feature-gates Linux event-loop implementations. Risks/study notes: header-version check can mismatch the running kernel, and glibc stubs mean compile/link checks are only a partial runtime guarantee.

## `sources/lttng-tools/m4/ax_java_options.m4`
Purpose: adds configure flags for Java tool location and flags. Symbols/config: `--with-java-prefix`, `--with-javac-flags`, `--with-java-flags`, substitutions `JAVAPREFIX`, `JAVACFLAGS`, `JAVAFLAGS`, `JAVA`, `JAVAC`. Depends on user-provided options/environment. Integration role: common parameterization layer for the Java macro family. Risks/study notes: no validation of provided paths or flags.

## `sources/lttng-tools/m4/ax_jni_include_dir.m4`
Purpose: discovers JNI include directories from `JAVA_HOME`, `JAVAC`, or `javac` path. Symbols/config: `AX_JNI_INCLUDE_DIR`, `JNI_INCLUDE_DIRS`, helper `_ACJNI_FOLLOW_SYMLINKS`. Depends on `AC_CANONICAL_HOST`, `AC_PATH_PROG`, platform-specific path heuristics, `sw_vers`, and `xcrun` on macOS. Integration role: provides include paths for native JNI compilation. Risks/study notes: platform heuristics are brittle, especially macOS/Xcode-specific logic and symlink chasing.

## `sources/lttng-tools/m4/ax_lib_socket_nsl.m4`
Purpose: discovers legacy socket/networking libraries. Symbols/config: `AX_LIB_SOCKET_NSL`, alias `LIB_SOCKET_NSL`. Depends on `AC_SEARCH_LIBS`/`AC_CHECK_LIB` for `gethostbyname` and `socket`. Integration role: smooths cross-platform networking linkage for older Unix variants. Risks/study notes: intentionally avoids unnecessary `-lnsl` because it can break some systems; ordering matters.

## `sources/lttng-tools/m4/ax_pkg_swig.m4`
Purpose: finds `swig`, optionally enforces a minimum version, and exports `SWIG_LIB`. Symbols/config: `AX_PKG_SWIG`, `SWIG`, `SWIG_LIB`, manual numeric version decomposition. Depends on `AC_PATH_PROGS`, `swig -version`, `swig -swiglib`, and shell arithmetic. Integration role: enables optional/generated language bindings. Risks/study notes: version parser assumes `major.minor.patch`; if SWIG output format changes, detection fails closed.

## `sources/lttng-tools/m4/ax_prog_bison_version.m4`
Purpose: validates `bison`/`yacc` version against a minimum. Symbols/config: `AX_PROG_BISON_VERSION`, `BISON_VERSION`. Depends on `YACC` or fallback `BISON`, `SED`, `GREP`, and `AX_COMPARE_VERSION`. Integration role: protects grammar-generation steps from old parser generators. Risks/study notes: output parsing is regex-based and tied to GNU Bison banner format.

## `sources/lttng-tools/m4/ax_prog_doxygen.m4`
Purpose: large Doxygen feature/configuration framework that emits tool checks, env substitutions, and Automake rules. Symbols/config: `DX_*_FEATURE`, `DX_INIT_DOXYGEN`, `DX_RULES`, `DX_ENV`, many `DX_FLAG_*` toggles. Depends on many external tools (`doxygen`, `perl`, `dot`, `latex`, `pdflatex`, etc.) and automake substitutions. Integration role: owns documentation build targets and cleanup lists. Risks/study notes: high complexity, many cross-feature dependencies, and rule generation is difficult to debug when a single tool is missing.

## `sources/lttng-tools/m4/ax_prog_flex_version.m4`
Purpose: validates `flex`/`lex` version against a minimum. Symbols/config: `AX_PROG_FLEX_VERSION`, `FLEX_VERSION`. Depends on `LEX` or fallback `FLEX`, `SED`, `GREP`, and `AX_COMPARE_VERSION`. Integration role: gates lexer regeneration. Risks/study notes: same banner-format fragility as the bison version probe.

## `sources/lttng-tools/m4/ax_prog_jar.m4`
Purpose: finds a `jar` archiver. Symbols/config: `AX_PROG_JAR`, alias `AC_PROG_JAR`, `JAR`. Depends on `JAVAPREFIX` and `AC_CHECK_PROGS`. Integration role: supports Java packaging steps. Risks/study notes: hard-fails if `jar` is unavailable.

## `sources/lttng-tools/m4/ax_prog_java.m4`
Purpose: finds a Java VM and verifies it works. Symbols/config: `AX_PROG_JAVA`, alias `AC_PROG_JAVA`, candidate list `kaffe java`, `JAVA`. Depends on `AX_PROG_JAVAC` and `AX_PROG_JAVA_WORKS`. Integration role: runtime half of the Java toolchain detection set. Risks/study notes: candidate list is dated; behavior still depends on `CLASSPATH`.

## `sources/lttng-tools/m4/ax_prog_java_works.m4`
Purpose: compiles and runs a trivial Java program to validate the VM/compiler pair. Symbols/config: `AX_PROG_JAVA_WORKS`, cache `ac_cv_prog_java_works`. Depends on `JAVAC`, `JAVA`, `JAVACFLAGS`, `JAVAFLAGS`, and temporary `Test.java`. Integration role: turns Java detection from presence check into executable sanity check. Risks/study notes: uses legacy `AC_TRY_COMMAND`; writes temporary files in build dir and assumes classpath `.` works.

## `sources/lttng-tools/m4/ax_prog_javac.m4`
Purpose: finds a Java compiler and verifies it works. Symbols/config: `AX_PROG_JAVAC`, alias `AC_PROG_JAVAC`, compiler list `"gcj -C" guavac jikes javac`, `JAVAC`. Depends on `AX_PROG_JAVAC_WORKS`. Integration role: compile-time half of Java toolchain setup. Risks/study notes: tool list reflects older ecosystems; hard-fails if no compiler is found.

## `sources/lttng-tools/m4/ax_prog_javac_works.m4`
Purpose: sanity-checks the chosen Java compiler by compiling a trivial class. Symbols/config: `AX_PROG_JAVAC_WORKS`, cache `ac_cv_prog_javac_works`. Depends on `JAVAC`, `JAVACFLAGS`, and temp `Test.java`. Integration role: prevents later Java macro failures from a broken compiler choice. Risks/study notes: only checks compile, not runtime compatibility.

## `sources/lttng-tools/m4/ax_prog_javah.m4`
Purpose: finds `javah` and adjusts `CPPFLAGS` so `<jni.h>` can preprocess. Symbols/config: `AX_PROG_JAVAH`, helper `_ACJAVAH_FOLLOW_SYMLINKS`, `JAVAH`. Depends on `AC_CANONICAL_BUILD`, `AC_PROG_CPP`, `javah`, and JDK include layout heuristics. Integration role: legacy JNI header-generator support. Risks/study notes: `javah` is removed from modern JDKs, so this path is legacy-sensitive.

## `sources/lttng-tools/m4/ax_pthread.m4`
Purpose: comprehensive POSIX thread detection across many Unix variants and compilers. Symbols/config: `AX_PTHREAD`, `PTHREAD_LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_CC`, `PTHREAD_CXX`, `HAVE_PTHREAD`, `HAVE_PTHREAD_PRIO_INHERIT`, possible redefine of `PTHREAD_CREATE_JOINABLE`. Depends on platform-specific flag/library probes, compile+link tests, and host OS heuristics. Integration role: critical portability layer for threaded binaries like `consumerd` and `relayd`. Risks/study notes: complex ordering is intentional; small edits can regress obscure platforms.

## `sources/lttng-tools/m4/ax_require_defined.m4`
Purpose: M4-time assertion that another macro exists. Symbols/config: `AX_REQUIRE_DEFINED`. Depends on `m4_ifndef`. Integration role: catches missing imported `.m4` files earlier than generated `configure` failures. Risks/study notes: purely a macro hygiene tool.

## `sources/lttng-tools/m4/ax_try_compile_java.m4`
Purpose: compiles a caller-provided Java snippet, optionally importing one class. Symbols/config: `AX_TRY_COMPILE_JAVA`, alias `AC_TRY_COMPILE_JAVA`. Depends on `AX_PROG_JAVAC`, `JAVACFLAGS`, temp `Test.java`. Integration role: primitive used by higher-level Java class/tool checks. Risks/study notes: leaves temp files on success by design for inspection; error path conditionally removes them.

## `sources/lttng-tools/m4/ax_try_run_java.m4`
Purpose: compiles and runs a caller-provided Java snippet. Symbols/config: `AX_TRY_RUN_JAVA`, alias `AC_TRY_RUN_JAVA`. Depends on `AX_PROG_JAVAC`, `AX_PROG_JAVA`, temp `Test.java`. Integration role: runtime-capability probe for Java macros. Risks/study notes: generated source uses `include $1;` rather than `import $1;`, which looks suspicious and is worth verifying if this macro is actually used.

## `sources/lttng-tools/pre-inst-env.in`
Purpose: wrapper that runs tools from the build tree before installation. Symbols/config: exports `LTTNG_SESSION_CONFIG_XSD_PATH`, `LTTNG_CONSUMERD32_BIN`, `LTTNG_CONSUMERD64_BIN`, `LTTNG_SESSIOND_PATH`, `LTTNG_MANPATH`, `LTTNG_MAN_BIN_PATH`, and prepends build-tree bin/man paths. Depends on `realpath`, generated `@abs_top_*@` substitutions, and `man`. Integration role: developer/test harness for executing uninstalled binaries with the right runtime paths. Risks/study notes: assumes `realpath` exists and binds both 32-bit and 64-bit consumerd vars to the same binary path in this template.

## `sources/lttng-tools/pyproject.toml`
Purpose: minimal Python project/tooling metadata. Symbols/config: `requires-python = ">= 3.5"` and an empty `[tool.black]` table. Depends on Python packaging tools and Black if used. Integration role: mainly signals Python baseline and formatter presence. Risks/study notes: no package metadata, dependencies, or tool options are defined here.

## `sources/lttng-tools/src/Makefile.am`
Purpose: top-level source subtree fan-out. Symbols/config: `SUBDIRS = vendor common lib bin`. Depends on Automake recursion. Integration role: establishes build order for major code areas. Risks/study notes: simple but directory ordering can matter for generated headers/libs.

## `sources/lttng-tools/src/bin/Makefile.am`
Purpose: conditionally selects which binaries are built. Symbols/config: `BUILD_BIN_LTTNG*` conditionals appending subdirectories. Depends on configure-generated Automake conditionals. Integration role: binary enablement switchboard. Risks/study notes: missing conditionals upstream will silently skip binaries here.

## `sources/lttng-tools/src/bin/lttng-consumerd/Makefile.am`
Purpose: defines the `lttng-consumerd` program build. Symbols/config: `lttnglibexec_PROGRAMS`, source list, `LDADD`, `LDFLAGS=-rdynamic`, optional `UST_CTL_LIBS`, `UST_CFLAGS`, `DL_LIBS`. Depends on many internal common libraries and optional UST control support/instrumentation. Integration role: links the consumer daemon against buffering, health, scheduling, tracepoint, and atomic support. Risks/study notes: instrumentation changes both link and compile flags; `-rdynamic` expands exported symbol surface.

## `sources/lttng-tools/src/bin/lttng-consumerd/health-consumerd.cpp`
Purpose: health-check server thread for `lttng-consumerd`. Important symbols: global `health_quit_pipe`, internal `health_unix_sock_path`, `setup_health_path()`, `thread_manage_health_consumerd()`, and `send_unix_sock()`. Depends on consumer type discovery, default socket-path macros, `lttcomm_*` Unix-socket helpers, `lttng_poll_*`, RCU registration, and `health_check_state()`. Integration role: exposes per-thread health status to external clients and decrements `lttng_consumer_ready` only after the socket is ready. Risks/study notes: uses `LTTNG_ASSERT(msg.cmd == HEALTH_CMD_CHECK)` on peer input, unlinks the socket on exit, and relies on correct consumer type/default path mapping.

## `sources/lttng-tools/src/bin/lttng-consumerd/health-consumerd.hpp`
Purpose: declares consumerd-specific health types and the health thread API. Symbols/config: `enum health_type_consumerd`, `health_consumerd`, `thread_manage_health_consumerd`, `health_quit_pipe`. Depends on `<lttng/health-internal.hpp>`. Integration role: shared contract between the main daemon and health thread implementation. Risks/study notes: enum order implicitly maps to bits in health replies.

## `sources/lttng-tools/src/bin/lttng-consumerd/lttng-consumerd.cpp`
Purpose: main program for the trace consumer daemon. Important symbols: global option vars, `opt_type`, `the_consumer_context`, `lttng_consumer_get_type()`, `sighandler()`, `set_signal_handler()`, `parse_args()`, `set_ulimit()`, tracepoint loader helpers, `create_pid_file()`, and `main()`. Depends on common consumer APIs, run-as worker setup, RCU, pthreads, Unix sockets, default path macros, optional UST tracepoint instrumentation, and health thread synchronization via `lttng_consumer_ready`. Integration role: parses mode (`kernel` vs `UST`), daemonizes, creates PID/error/command paths, initializes consumer context, spawns health/channel/metadata/data/sessiond threads, and tears everything down in ordered joins/barriers. Risks/study notes: signal handler touches shared state, daemon mode closes all FDs after `daemon()`, readiness spins on `usleep`, and multiple cleanup labels make control-flow correctness important.

## `sources/lttng-tools/src/bin/lttng-consumerd/lttng-consumerd.hpp`
Purpose: small public header for consumerd globals and exported type query. Symbols/config: `NR_LTTNG_CONSUMER_READY`, `lttng_consumer_ready`, `tracing_group_name`, `extern "C" LTTNG_EXPORT lttng_consumer_get_type()`. Depends on `<common/consumer/consumer.hpp>`. Integration role: supports cross-file access and test `dlsym` of consumer type. Risks/study notes: exported C linkage is an ABI choice explicitly made for tests.

## `sources/lttng-tools/src/bin/lttng-consumerd/testpoint.hpp`
Purpose: declares an internal testpoint for the consumerd data thread. Symbols/config: `TESTPOINT_DECL(consumerd_data_thread_poll)`. Depends on common testpoint infrastructure. Integration role: hook for tests/fault injection around polling behavior. Risks/study notes: ABI/name stability matters only to the testpoint system, not public users.

## `sources/lttng-tools/src/bin/lttng-crash/Makefile.am`
Purpose: defines the `lttng-crash` utility build. Symbols/config: `INSTALL_BIN_PATH` CPP define, optional embedded-manpage include path, `bin_PROGRAMS`, `LDADD` on common/config/version libs. Depends on `EMBED_HELP` conditional and internal libraries. Integration role: builds the crash-trace extraction/viewing tool. Risks/study notes: compile-time embed-help path must match generated manpage header location.

## `sources/lttng-tools/src/bin/lttng-crash/lttng-crash.cpp`
Purpose: CLI tool that extracts ring-buffer crash dumps into readable traces and optionally launches a viewer. Important symbols: crash ABI structs (`crash_abi_unknown/0_0/1_0`), normalized `lttng_crash_layout`, `parse_args()`, `get_crash_layout*()`, `copy_crash_subbuf()`, `extract_*()` and recursive delete/view helpers. Depends on common I/O helpers, endian swaps, viewer spawning, filesystem traversal, and embedded ABI knowledge of LTTng UST ring buffers. Integration role: converts raw per-buffer dump files plus metadata into an output trace directory, then optionally displays it. Risks/study notes: this is binary-format-sensitive code with packed structs, direct pointer casts, byte-order handling, and manual path building; kernel crash layout is explicitly unsupported, and several string/path manipulations are delicate.

## `sources/lttng-tools/src/bin/lttng-relayd/Makefile.am`
Purpose: defines the `lttng-relayd` build and source inventory. Symbols/config: `INSTALL_BIN_PATH`, `INSTALL_LIB_PATH`, optional embedded help, long source list, `LDADD` against URCU and many internal libs, optional instrumentation flags. Depends on numerous relayd translation units plus internal comm/health/testpoint/tracepoint libs. Integration role: links the relay daemon responsible for remote trace reception/live viewing. Risks/study notes: source list itself shows protocol-versioned command parsers and many stateful subsystems.

## `sources/lttng-tools/src/bin/lttng-relayd/backward-compatibility-group-by.cpp`
Purpose: reconstructs a “group output by session” path for older producers. Important symbols: `DATETIME_REGEX` and `backward_compat_group_by_session()`. Depends on `regex.h`, `time_to_datetime_str()`, session name/hostname invariants, and path tokenization with `strtok_r`. Integration role: compatibility layer for producer versions `>= 2.4` and `< 2.11` when deriving relay output paths. Risks/study notes: logic is heuristic because old protocol paths are ambiguous; path parsing assumes `/` is absent from session names and hostnames, and false-positive datetime matches are explicitly discussed.

## `sources/lttng-tools/src/bin/lttng-relayd/backward-compatibility-group-by.hpp`
Purpose: declares the backward-compatibility path rewrite helper. Symbols/config: `backward_compat_group_by_session()`. Depends only on `time_t`. Integration role: public declaration for relayd path/grouping code. Risks/study notes: returned string is heap-allocated and caller-owned.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-1.cpp`
Purpose: parses relay protocol 2.1 add-stream payloads. Important symbols: `cmd_recv_stream_2_1()`, local `lttcomm_relayd_add_stream`. Depends on `lttng_buffer_view`, relay protocol struct definitions, and bounded `lttng_strnlen`. Integration role: decodes path/channel names from older relay clients. Risks/study notes: validates NUL termination and length but still allocates raw `char *` results that callers must free.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-1.hpp`
Purpose: declaration of the protocol 2.1 stream parser. Symbols/config: `cmd_recv_stream_2_1()`. Depends on relayd types and buffer-view API. Integration role: included via `cmd.hpp` for version-dispatched parsing. Risks/study notes: API ownership semantics are implicit in comments rather than types.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-11.cpp`
Purpose: parses relay protocol 2.11 session-creation and add-stream payloads. Important symbols: `cmd_create_session_2_11_base_common()`, `cmd_create_session_2_11()`, `cmd_recv_stream_2_11()`. Depends on big-endian conversions, `lttng_buffer_view` slicing/validation, relay protocol structs, `lttng_uuid`, and max-size constants. Integration role: common parser for a newer variable-length protocol that carries session/base-path names, chunk info, creation time, UUID, and tracefile metadata. Risks/study notes: careful payload-size and NUL-termination validation is present; this file is central for network-facing safety and should be read alongside later protocol revisions.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-11.hpp`
Purpose: declarations for 2.11 session/stream parsing helpers. Symbols/config: prototypes for `cmd_create_session_2_11_base_common`, `cmd_create_session_2_11`, `cmd_recv_stream_2_11`. Depends on buffer-view and UUID types. Integration role: reuse point for later protocol versions such as 2.15. Risks/study notes: the “base_common” split is an intentional compatibility seam.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-15.cpp`
Purpose: extends 2.11 session parsing with protocol 2.15’s trace-format field. Important symbols: `cmd_create_session_2_15()`. Depends on `cmd_create_session_2_11_base_common()`, endian conversion, `lttcomm_relayd_create_session_2_15`, and `enum lttng_trace_format`. Integration role: allows relayd to distinguish supported trace formats (`CTF 1.8` vs `CTF 2`) when creating sessions. Risks/study notes: rejects unknown enum values early, making this a protocol-version ABI gate.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-15.hpp`
Purpose: declaration of the protocol 2.15 session parser. Symbols/config: `cmd_create_session_2_15()`. Depends on buffer-view, UUID, and session trace-format enum headers. Integration role: versioned parser entry point for newer clients. Risks/study notes: adds one more outward-facing ABI parameter (`trace_format`) to caller flow.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-2.cpp`
Purpose: parses relay protocol 2.2 add-stream payloads with tracefile rotation fields. Important symbols: `cmd_recv_stream_2_2()`. Depends on fixed-size protocol struct, endian conversion for `tracefile_size/count`, and string-length validation. Integration role: supports older clients with rotation metadata but fixed-layout names. Risks/study notes: like 2.1, returns heap-allocated strings and assumes callers manage them correctly.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-2.hpp`
Purpose: declaration of the protocol 2.2 stream parser. Symbols/config: `cmd_recv_stream_2_2()`. Depends on buffer-view API. Integration role: included in relayd’s versioned command parser set. Risks/study notes: interface mirrors 2.1 plus rotation outputs.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-4.cpp`
Purpose: parses relay protocol 2.4 create-session payloads. Important symbols: `cmd_create_session_2_4()`. Depends on fixed-layout `lttcomm_relayd_create_session_2_4`, bounded string checks, and endian conversion. Integration role: old-session parser before variable-length 2.11 payloads. Risks/study notes: `snapshot` is read as a 32-bit integer and assigned to `bool`, so protocol encoding assumptions matter.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-4.hpp`
Purpose: declaration of the protocol 2.4 session parser. Symbols/config: `cmd_create_session_2_4()`. Depends on relayd and buffer-view headers. Integration role: one branch in relayd’s backward protocol compatibility matrix. Risks/study notes: fixed-size payload ABI means struct packing/layout must match sender side.

## `sources/lttng-tools/src/bin/lttng-relayd/cmd.hpp`
Purpose: umbrella include for all shown versioned relay command parsers. Symbols/config: includes `cmd-2-1`, `2-2`, `2-4`, `2-11`, `2-15`. Depends on those headers only. Integration role: simplifies parser dispatch inclusion elsewhere in relayd. Risks/study notes: header order can matter if shared declarations/macros collide, though none are visible here.

## `sources/lttng-tools/src/bin/lttng-relayd/connection.cpp`
Purpose: manages relay connection lifetime, lookup, protocol state, and deferred destruction. Important symbols: `connection_get()`, `connection_get_by_sock()`, `connection_reset_protocol_state()`, `connection_create()`, `connection_put()`, `connection_ht_add()`, `connection_set_session()`, plus internal `rcu_free_connection()`/`connection_release()`. Depends on URCU refs and read locks, relay connection/session/viewer-session structures, hash tables, dynamic buffers, and socket wrappers. Integration role: core ownership layer between socket acceptance, protocol parsing state machines, and associated relay/viewer sessions. Risks/study notes: reference counting and RCU deletion are correctness-critical; `connection_reset_protocol_state()` mixes control/data state members and deserves close review when debugging protocol handling.
