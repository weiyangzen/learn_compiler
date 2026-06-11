## `sources/lttng-ust/m4/ae_pprint.m4`
Purpose: local pretty-printing macros for `configure` output. Key symbols are `AE_PPRINT_INIT`, indent/tab-stop setters, property printers, and warning/error helpers; `AE_PPRINT_INIT` probes `tput`, terminal interactivity, and 256-color support before populating shell variables used by later macros. Dependencies are core Autoconf/M4 primitives plus runtime `tput`; integration role is purely UX for configure-time diagnostics, not feature detection. Risks/study notes: heavy mixing of M4-time substitution with shell-time evaluation means quoting is fragile, and boolean helpers expect shell expressions yielding `0/1`.

## `sources/lttng-ust/m4/ae_pthread_getname_np.m4`
Purpose: configure probe for platform-specific `pthread_getname_np` spellings/signatures. It requires `AX_PTHREAD`, temporarily injects `PTHREAD_CFLAGS`/`PTHREAD_LIBS`, and defines one of `HAVE_PTHREAD_GETNAME_NP_WITH_TID`, `...WITHOUT_TID`, or `HAVE_PTHREAD_GET_NAME_NP_WITH_TID` via link tests. Integration role is to feed `src/common/compat/pthread.h` with the right compile-time dispatch. Risk: it is signature-detection only; semantic differences like max length or return conventions are handled later in the compatibility wrapper.

## `sources/lttng-ust/m4/ae_pthread_setname_np.m4`
Purpose: companion probe for `pthread_setname_np` variants. It also depends on `AX_PTHREAD`, tests Linux/Solaris/FreeBSD/Mac spellings, and emits `HAVE_PTHREAD_SETNAME_NP_WITH_TID`, `...WITHOUT_TID`, or `HAVE_PTHREAD_SET_NAME_NP_WITH_TID`. Integration role is direct support for `lttng_pthread_setname_np()` in the compat header. Risk: like the get-name macro, it only proves linkability; caller-side normalization of error behavior is still necessary.

## `sources/lttng-ust/m4/ax_append_compile_flags.m4`
Purpose: convenience macro to append only compiler flags that compile successfully. Important symbols are `AX_APPEND_COMPILE_FLAGS`, `AX_CHECK_COMPILE_FLAG`, and `AX_APPEND_FLAG`; it loops through a flag list and conditionally updates a target flags variable. Integration role is build hygiene around optional warnings/optimizations. Study note: this macro is thin glue, so behavior is mostly inherited from the two required helper macros.

## `sources/lttng-ust/m4/ax_append_flag.m4`
Purpose: idempotently append one flag to a shell variable such as `CFLAGS`. It uses `AS_VAR_*` helpers, defaults to the current language’s flags variable, and logs whether the flag was already present. Integration role is low-level flag list management reused by other archive macros. Risk: duplicate detection is substring/space based, so unusual flags containing spaces or overlapping tokens can be tricky.

## `sources/lttng-ust/m4/ax_c___attribute__.m4`
Purpose: detect compiler support for GNU `__attribute__`. It caches `ax_cv___attribute__`, compiles a tiny C fragment using `__attribute__((unused))`, and defines `HAVE___ATTRIBUTE__` on success. Integration role is enabling attribute-based source conditionals elsewhere in the project. Study note: this is feature availability only, not per-attribute granularity.

## `sources/lttng-ust/m4/ax_check_class.m4`
Purpose: Java configure helper that tests whether a named class is available on `CLASSPATH`. It requires `AX_PROG_JAVA`, normalizes class names into cache/`HAVE_*` variables, and delegates compilation to `AX_TRY_COMPILE_JAVA`. Integration role is optional Java feature gating. Risks: the macro uses layered `eval` and dynamic cache variable names, so it is hard to audit and sensitive to shell quoting.

## `sources/lttng-ust/m4/ax_check_classpath.m4`
Purpose: informational macro that echoes the current `CLASSPATH`. There is no detection logic beyond checking whether the variable is empty. Integration role is user-facing diagnostics for the Java configure path. Study note: it writes directly with `echo`, so it is not cached and has no machine-readable output.

## `sources/lttng-ust/m4/ax_check_compile_flag.m4`
Purpose: probe whether the active compiler accepts a specific flag. It temporarily appends `EXTRA-FLAGS` and the candidate flag to the language flags, runs `AC_COMPILE_IFELSE`, and caches the result in a flag-specific variable. Integration role is foundational for optional warning/optimization probes. Risk: “accepts” means “compiles without error”; warnings are ignored unless extra flags turn them into errors.

## `sources/lttng-ust/m4/ax_check_rqrd_class.m4`
Purpose: required-class wrapper around `AX_CHECK_CLASS`. It transforms a dotted class name, runs the class test, and aborts configure with `AC_MSG_ERROR` if `HAVE_LAST_CLASS` is `no`. Integration role is hard dependency enforcement for Java components. Study note: it relies on the side effect contract of `AX_CHECK_CLASS`, not an explicit return value.

## `sources/lttng-ust/m4/ax_compare_version.m4`
Purpose: generic version-string comparator for configure logic. It canonicalizes versions by zero-padding numeric components, supports `eq/ne/le/ge/lt/gt` plus bounded `eqN/neN`, and sets shell variable `ax_compare_version` while optionally executing actions. Integration role is portable version gating without relying on shell-specific numeric parsing. Risks: implementation is shell/sed/sort heavy, so correctness depends on canonicalization assumptions and locale-stable sort behavior.

## `sources/lttng-ust/m4/ax_cxx_compile_stdcxx.m4`
Purpose: detect and enable baseline C++11/14/17/20 support. It tries default mode first, then GNU and strict switches, caches per-switch results, updates `CXX`/`CXXCPP`, defines `HAVE_CXX$VERSION`, and can fail hard if support is mandatory. Dependencies are Autoconf C++ language support and large embedded test bodies covering representative language features. Integration role is build configuration for any C++-using subset; study note: the test source doubles as documentation of the minimum accepted feature set.

## `sources/lttng-ust/m4/ax_jni_include_dir.m4`
Purpose: discover JNI header include directories. It derives a JDK root from `JAVA_HOME`, `JAVAC`, or `javac`, follows symlinks, handles macOS framework layouts specially, and populates `JNI_INCLUDE_DIRS` with generic plus OS-specific include subdirs. Integration role is native/JNI build setup. Risks: path heuristics are platform-specific and shell-command driven (`sw_vers`, `xcrun`, symlink parsing), so newer JDK layouts may need updates.

## `sources/lttng-ust/m4/ax_prog_jar.m4`
Purpose: find a usable `jar` tool. It honors `JAVAPREFIX`/`JAR`, probes `jar`, errors if not found, and exposes `@JAR@`. Integration role is Java packaging support. Study note: it only checks presence, not whether the tool works.

## `sources/lttng-ust/m4/ax_prog_java.m4`
Purpose: locate a Java VM and validate it. It searches `kaffe` then `java`, optionally under `JAVAPREFIX`, errors if missing, and calls `AX_PROG_JAVA_WORKS`. Integration role is the root of the project’s legacy Java toolchain detection stack. Risk: the candidate list is historically dated and may not reflect modern runtimes beyond `java`.

## `sources/lttng-ust/m4/ax_prog_java_works.m4`
Purpose: verify that the chosen Java VM can run a trivial program and that a Java compiler exists. It may invoke `AX_PROG_JAVAC`, writes `Test.java`, compiles it, runs it with `-classpath .`, caches `ac_cv_prog_java_works`, and aborts on failure. Integration role is end-to-end sanity checking for Java execution. Risk: it depends on write access to the build directory and on `CLASSPATH` behavior not interfering.

## `sources/lttng-ust/m4/ax_prog_javac.m4`
Purpose: find a Java compiler. It searches `gcj -C`, `guavac`, `jikes`, `javac`, errors if none are found, and runs `AX_PROG_JAVAC_WORKS`. Integration role is configure-time Java compilation capability. Study note: the candidate list shows legacy portability goals more than current Java practice.

## `sources/lttng-ust/m4/ax_prog_javac_works.m4`
Purpose: verify that the selected Java compiler can compile a trivial source file. It caches `ac_cv_prog_javac_works`, writes `Test.java`, invokes `$JAVAC $JAVACFLAGS`, and errors on failure. Integration role is compiler sanity checking reused by higher-level Java macros. Risk: no runtime verification; it only proves bytecode generation.

## `sources/lttng-ust/m4/ax_prog_javah.m4`
Purpose: find `javah` and make `<jni.h>` preprocessable. It probes `JAVAH`, follows symlinks to infer include directories, adds generic and machine-dependent JNI include paths to `CPPFLAGS`, and warns if `jni.h` still cannot be included. Integration role is legacy JNI header-generation support. Risk: `javah` is obsolete in modern JDKs, so this path is inherently compatibility-focused.

## `sources/lttng-ust/m4/ax_pthread.m4`
Purpose: major portability macro for POSIX threads. It probes many compiler/library flag combinations, special-cases OS families and Clang quirks, exports `PTHREAD_LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_CC`, `PTHREAD_CXX`, and may define `HAVE_PTHREAD`, `PTHREAD_CREATE_JOINABLE`, and `HAVE_PTHREAD_PRIO_INHERIT`. Integration role is foundational: later pthread-name probes and threaded library builds depend on it. Risks/study notes: this is one of the most ABI-relevant configure files because wrong flags change both visibility of pthread APIs and required link flags; read it together with any build failures on exotic toolchains.

## `sources/lttng-ust/m4/ax_require_defined.m4`
Purpose: fail early if another M4 macro is missing. `AX_REQUIRE_DEFINED` is a pure M4 guard around `m4_ifndef(..., m4_fatal(...))`. Integration role is defensive infrastructure for optional imported archive macros. Study note: unlike `AC_REQUIRE`, it checks existence only and does not expand the dependency.

## `sources/lttng-ust/m4/ax_sys_weak_alias.m4`
Purpose: detect how the toolchain expresses weak aliases and whether aliases work across object files. It tests attribute-based aliases, `#pragma weak`, HP secondary definitions, and Cray duplicate pragmas, then defines `HAVE_SYS_WEAK_ALIAS*` macros and substitutes `WEAK_ALIAS`/`WEAK_ALIAS_CROSSFILE`. Integration role is ABI/toolchain-sensitive support for optional symbol indirection. Risk: cross-file behavior is probed by synthesizing multiple test files and rewriting `ac_link`, so failures here are subtle but important for symbol-resolution correctness.

## `sources/lttng-ust/m4/ax_try_compile_java.m4`
Purpose: compile arbitrary Java snippets during configure. It requires `AX_PROG_JAVAC`, emits a temporary `Test.java` with optional `import`, compiles it, and executes caller-provided success/failure actions. Integration role is the low-level Java probe primitive used by class-detection macros. Risk: generated source is simplistic and assumes the tested code fits inside a single `Test` class body.

## `sources/lttng-ust/m4/ax_try_run_java.m4`
Purpose: compile and run arbitrary Java snippets during configure. It requires both compiler and VM macros, builds `Test.java`, executes it, and dispatches success/failure actions. Integration role is runtime Java capability probing. Risk/study note: the template uses `include $1;` rather than Java `import`, which looks suspicious and suggests this macro is rarely exercised or legacy.

## `sources/lttng-ust/src/Makefile.am`
Purpose: top-level source subtree composition. It always descends into `common` and `lib`, and conditionally into `python-lttngust` behind `ENABLE_PYTHON_AGENT`. Integration role is Automake orchestration for the source build graph. Study note: this file only defines directory-level structure, so most build semantics live in child `Makefile.am` files.

## `sources/lttng-ust/src/common/Makefile.am`
Purpose: defines the internal common-layer build products and private headers. It exposes many internal headers, builds convenience libraries (`libcounter`, `libringbuffer`, `libcommon`, `libustcomm`, etc.), adds `-lrt` and optional `-lnuma`, and tags each library with `UST_COMPONENT` for logging/component identity. Integration role is central: nearly all core shared runtime pieces are assembled here before being linked into higher-level libraries. Risks: headers marked `noinst_HEADERS` still include ABI-relevant symbols, and NUMA/RT linkage choices here materially affect runtime behavior.

## `sources/lttng-ust/src/common/align.h`
Purpose: alignment/page-size helpers. Important macros are `LTTNG_UST_PAGE_SIZE`, `LTTNG_UST_PAGE_MASK`, and `LTTNG_UST_ALIGN`; page size comes from `sysconf(_SC_PAGE_SIZE)` or `PAGE_SIZE`. Integration role is low-level buffer/shared-memory layout math. Risk: `LTTNG_UST_PAGE_SIZE` may be a function call, not a constant, so callers must treat it as runtime-valued.

## `sources/lttng-ust/src/common/bitfield.h`
Purpose: endian-aware, signedness-safe bitfield read/write macros. It implements masking, safe shifts, and `bt_bitfield_{read,write}_{le,be}` using `__typeof__`, two’s-complement assumptions, and `lttng/ust-endian.h`. Integration role is binary layout/serialization support, likely for trace payload packing. Risks: macro-heavy code has strict preconditions on shift ranges and type sizes; correctness depends on native/compiler integer semantics that are asserted but still subtle.

## `sources/lttng-ust/src/common/bitmap.h`
Purpose: tiny atomic bitmap API. It computes word/bit positions and uses userspace RCU atomics (`uatomic_or`, `uatomic_and`, `CMM_LOAD_SHARED`) for set/clear/test. Integration role is tracking per-counter overflow/underflow flags without locks. Risk: it assumes `unsigned long`-sized storage and uses `1U << bit`, so portability depends on `bit < CAA_BITS_PER_LONG`.

## `sources/lttng-ust/src/common/clock.h`
Purpose: trace clock abstraction. It declares `struct lttng_ust_trace_clock`, external global `lttng_ust_trace_clock`, and inline readers that fall back to `CLOCK_MONOTONIC` if no custom clock is installed. Integration role is timestamp sourcing across the tracing runtime. Risk: readers rely on shared-pointer publication and dependency barriers, so initialization ordering matters.

## `sources/lttng-ust/src/common/compat/dlfcn.h`
Purpose: glibc-specific workaround header for incorrect `leaf` annotations on dynamic loader APIs. It temporarily renames `dlopen`/`dlclose`/`dlsym`/`dlerror`/GNU extensions while including `<dlfcn.h>`, then redeclares them without the problematic attributes. Integration role is protecting optimizer assumptions in code that calls into the loader. Risk: must be included before the system `dlfcn.h`, enforced by a preprocessor error.

## `sources/lttng-ust/src/common/compat/errno.h`
Purpose: normalize `ENODATA` availability. If the platform lacks `ENODATA`, it aliases it to `ENOMSG`. Integration role is small portability shim for common error handling. Study note: semantic equivalence is pragmatic, not perfect.

## `sources/lttng-ust/src/common/compat/mmap.h`
Purpose: normalize `MAP_POPULATE` usage. It exports `LTTNG_MAP_POPULATE` as `MAP_POPULATE` only on Linux where available, otherwise `0`. Integration role is optional prefaulting of shared mappings without littering platform checks through the codebase. Risk: on non-Linux systems “populate” silently becomes a no-op.

## `sources/lttng-ust/src/common/compat/pthread.h`
Purpose: runtime wrapper for thread name get/set across OS-specific APIs. It dispatches using configure-defined `HAVE_PTHREAD_*` macros or Linux `prctl` fallbacks, and normalizes length handling against `LTTNG_UST_ABI_PROCNAME_LEN`. Integration role is the project-facing thread-name API used by higher layers without platform `#ifdef`s. Risks: behavior differs subtly by backend, especially error returns for oversize names and Linux fallback semantics.

## `sources/lttng-ust/src/common/compat/tid.h`
Purpose: portable `lttng_gettid()` implementation. It prefers libc `gettid()`, then raw `syscall(__NR_gettid)`, then falls back to `getpid()`. Integration role is thread identity retrieval where kernel TID matters but may not be exposed uniformly. Risk: the fallback collapses thread ID to process ID, so callers must tolerate reduced fidelity on unsupported platforms.

## `sources/lttng-ust/src/common/core.c`
Purpose: core transport/utility glue. It owns in-process lists of buffer/counter transports, register/unregister/find helpers, dummy context field handlers, `$app.` context-name detection, and allocation/free logic for channel buffer/counter wrapper objects. Dependencies include tracer/event structures and list primitives from the broader runtime. Risks: allocation/free paths are manual and type-switched; mismatched `chan->type` or partial initialization bugs would be fatal.

## `sources/lttng-ust/src/common/counter-clients/clients.c`
Purpose: initialize and tear down built-in counter transport clients. It currently wires only the per-CPU modular 32-bit and 64-bit implementations, in symmetrical init/exit order. Integration role is registration bootstrap for counter backends during library startup/shutdown. Study note: client availability is compile-time fixed here.

## `sources/lttng-ust/src/common/counter-clients/clients.h`
Purpose: hidden declarations for counter client registration entry points. Symbols include aggregate init/exit plus specific 32-bit and 64-bit per-CPU modular client hooks, all with hidden visibility. Integration role is internal linkage between bootstrap code and concrete transport implementations. Study note: there is no public API surface here.

## `sources/lttng-ust/src/common/counter-clients/percpu-32-modular.c`
Purpose: concrete counter transport for per-CPU 32-bit modular arithmetic counters. It fixes a `lib_counter_config`, validates dimensions, creates/destroys `lib_counter` instances, maps event-counter hits to index increments, and registers a `lttng_counter_transport` named `"counter-per-cpu-32-modular"`. Integration role is one selectable backend in the counter subsystem. Risks: only increment actions are supported in `counter_hit`, and dimensions with overflow/underflow tracking flags are rejected at creation.

## `sources/lttng-ust/src/common/counter-clients/percpu-64-modular.c`
Purpose: same transport pattern as the 32-bit file, but with `COUNTER_SIZE_64_BIT`. Important symbols and integration role are identical except for wider counters and backend name `"counter-per-cpu-64-modular"`. Risk/study note: behavior parity with the 32-bit version means maintenance drift between the two files is a likely review target.

## `sources/lttng-ust/src/common/counter/counter-api.h`
Purpose: inline arithmetic core for counter updates. It implements `lttng_counter_add/inc/dec` atop `__lttng_counter_add`, using atomic CAS loops, optional per-CPU to per-channel “global sum step” rebalancing, and overflow/underflow bitmap tracking. Integration role is hot-path counter mutation logic shared by transports. Risks: correctness depends on index validation, CPU lookup, atomic width support macros, and intentional modular unsigned arithmetic when operating on signed storage.

## `sources/lttng-ust/src/common/counter/counter-config.h`
Purpose: declarative config types for counter allocation, synchronization, arithmetic mode, and element size. `struct lib_counter_config` is the central knob set consumed by both transport implementations and generic counter code. Integration role is stable configuration plumbing across the counter subsystem. Study note: saturating arithmetic is declared but not implemented yet.

## `sources/lttng-ust/src/common/counter/counter-internal.h`
Purpose: internal helpers for dimensional indexing. It validates per-dimension bounds and flattens multi-dimensional indexes into a linear element offset using precomputed strides. Integration role is shared correctness logic used by add/read/clear paths. Risk: stride/index multiplication assumes prior successful stride initialization and no later config mutation.

## `sources/lttng-ust/src/common/counter/counter-types.h`
Purpose: private data-model definitions for counters. It defines dimension metadata, per-layout shared-memory state, arithmetic/saturation fields, global sum step unions, and the main `struct lib_counter`. Integration role is the backing ABI between generic counter code and transport wrappers. Study note: `expected_shm`/`received_shm` and `object_table` show that creation can be incremental, especially for daemon/consumer split setups.

## `sources/lttng-ust/src/common/counter/counter.c`
Purpose: non-inline lifecycle and read/aggregate/clear logic for counters. It computes strides, validates creation arguments, builds per-channel/per-CPU shared-memory layouts, tracks whether all expected SHM objects have arrived, and implements typed load/aggregate/reset operations with overflow propagation. Integration role is the main implementation behind the counter API and transports. Risks: SHM layout sizing is ABI-relevant, daemon vs. non-daemon creation paths diverge, and CPU-count assumptions come from the platform helper layer.

## `sources/lttng-ust/src/common/counter/counter.h`
Purpose: hidden public header for the internal counter library. It exposes creation, destruction, SHM attach/query, readiness, read/aggregate, and clear functions with hidden visibility. Integration role is the stable interface consumed by counter clients and likely other internal modules. Study note: the API separates config (`lib_counter_config`) from instance state (`lib_counter`) consistently.

## `sources/lttng-ust/src/common/counter/shm.c`
Purpose: shared-memory object-table implementation for counters. It allocates/mmaps backing storage, zeroes/truncates files, optionally uses NUMA-local allocation policy, appends existing SHM/memory objects, tracks FD ownership, and destroys mappings/FDs safely with the project’s FD tracker. Integration role is the memory-management substrate for the counter subsystem. Risks: mmap/file lifecycle is delicate, `zero_file` and `fsync` impose startup cost, and NUMA behavior is conditional on library/kernel support.

## `sources/lttng-ust/src/common/counter/shm.h`
Purpose: internal SHM API and safe pointer-dereference helpers. It declares object-table alloc/append/destroy functions, `lttng_counter_zalloc_shm`, alignment helpers, and macros that validate SHM reference index/offset pairs before producing typed pointers. Integration role is the safe accessor layer above raw shared-memory references. Risk: callers still need correct synchronization; pointer validation prevents bounds abuse, not races.

## `sources/lttng-ust/src/common/counter/shm_internal.h`
Purpose: core SHM reference representation. `struct lttng_counter_shm_ref` stores volatile object-table index and offset, and `DECLARE_LTTNG_COUNTER_SHMP` provides the tagged union used by typed SHM pointer wrappers. Integration role is compact ABI between shared-memory metadata and typed access macros. Study note: volatility signals cross-process/shared-memory mutation concerns.

## `sources/lttng-ust/src/common/counter/shm_types.h`
Purpose: basic SHM object/table/handle type definitions. It models memory-backed vs. fd-backed objects, allocation cursors, and the handle-to-table indirection used by pointer access helpers. Integration role is foundational type plumbing for all counter shared-memory operations. Risk: flexible-array `objects[]` layout means size/accounting bugs here would corrupt every consumer.

## `sources/lttng-ust/src/common/creds.h`
Purpose: credential sentinel constants. It defines `INVALID_UID` and `INVALID_GID` as `(uid_t)-1` and `(gid_t)-1`, mirroring kernel-style invalid IDs. Integration role is minor but useful for API/state initialization. Study note: there is no behavior here, only canonical sentinel values.

## `sources/lttng-ust/src/common/dynamic-type.c`
Purpose: runtime metadata for LTTng “dynamic type” tagged values. It builds an enum descriptor and a parallel array of event-field descriptors for each supported dynamic type, then exposes lookup functions for the variant field list and the tag field. Integration role is schema/trace-metadata generation for dynamically typed fields. Risk: the enum ordering is ABI/schema significant because lookup is direct by numeric tag.

## `sources/lttng-ust/src/common/dynamic-type.h`
Purpose: declaration side of the dynamic-type facility. It defines the `enum lttng_ust_dynamic_type` numeric space and hidden-visibility accessors returning type choices, a field for a specific tag, and the tag field itself. Integration role is the compile-time contract paired with `dynamic-type.c`. Study note: `_NR_LTTNG_UST_DYNAMIC_TYPES` is both bound and serialization table size.

## `sources/lttng-ust/src/common/elf.c`
Purpose: lightweight ELF reader for metadata extraction without libelf. It opens an ELF via the project FD tracker, parses native or byte-swapped headers/program headers/section headers, computes in-memory size, finds GNU build IDs from `PT_NOTE`, and extracts `.gnu_debuglink` filename/CRC pairs. Integration role is symbol/debug-info correlation support for tracing and introspection. Risks: all parsing is manual and file-descriptor/lseek based, so malformed input handling and offset arithmetic are critical.

## `sources/lttng-ust/src/common/elf.h`
Purpose: declarations and helpers for the manual ELF parser. It defines normalized header structs, note constants, byte-swap/copy macros, native-endianness helpers, and hidden prototypes for the parser/query functions. Integration role is the parser’s ABI boundary inside the common library. Study note: the code intentionally normalizes 32-bit and 64-bit ELF data into one internal representation.

## `sources/lttng-ust/src/common/err-ptr.h`
Purpose: Linux-kernel-style error-pointer helpers for userspace. It provides `ERR_PTR`, `PTR_ERR`, `IS_ERR_VALUE`, and `IS_ERR` with `MAX_ERRNO`-based tagging. Integration role is compact error transport through pointer-returning internal APIs. Risk: this convention only works if valid pointers cannot overlap the reserved high negative range.

## `sources/lttng-ust/src/common/events.c`
Purpose: enum descriptor interning/lookup in a session. `lttng_ust_enum_get_from_desc` hashes `enum_desc->name`, walks the target bucket in `session->priv->enums_ht`, and returns the matching runtime enum object by descriptor pointer identity. Integration role is metadata deduplication/lookup within event/session management. Risk: hash bucket selection is name-based but final equality is descriptor-pointer based, so identical names with distinct descriptor objects are treated as different unless upstream canonicalizes them.
