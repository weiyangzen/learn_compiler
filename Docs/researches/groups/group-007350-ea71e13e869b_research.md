## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/04-tp-provider.cpp`
**Purpose:** same-translation-unit constructor/destructor ordering test around provider creation. **Key symbols:** GNU `constructor`/`destructor` functions, `Obj g_obj_same_unit_*`, `TRACEPOINT_CREATE_PROBES`, and tracepoints `constructor_c_same_unit_before_provider` / `after_provider`. **Deps/integration:** pulls in `obj.h`, defines probes from `tp.h`, then emits events before and after provider inclusion to exercise UST initialization sequencing. **Risks/study:** behavior depends on compiler/linker init ordering; study how attribute constructors and global C++ object construction interleave.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/05-c-tp-after-provider.c`
**Purpose:** C-side cross-unit test that emits tracepoints from constructor/destructor functions after the provider exists elsewhere. **Key symbols:** `test_constructor5`, `test_destructor5`, `tracepoint(tp, constructor_c_across_units_after_provider)`. **Deps/integration:** only depends on `tp.h`; it is the “consumer” side of the cross-TU/provider-order test. **Risks/study:** assumes probe definitions are linked in another unit; missing provider linkage would fail at build/link time.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/05-tp-after-provider.cpp`
**Purpose:** C++ variant of the same cross-unit “after provider” constructor/destructor test, plus a global object trace emitter. **Key symbols:** constructor/destructor functions and `Obj g_obj_across_units_after_provider`. **Deps/integration:** uses `obj.h` and `tp.h`; combines C++ object lifetime events with plain constructor/destructor callbacks. **Risks/study:** same init-order sensitivity as other constructor tests, with added C++ static object lifetime effects.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/Makefile.am`
**Purpose:** Automake recipe for constructor-order test apps and helper libraries in both static-archive and shared-library layouts. **Key configuration:** `WARN_FLAGS` suppress tracepoint-header warnings, `FORCE_SHARED_LIB_OPTIONS` forces noinst shared libs when shared builds are enabled, and `NO_SHARED` gates `.so` variants. **Deps/integration:** builds probe-definition/provider libs (`libtp-*`), four test executables (`gen-ust-events-*`), and `uses_heap`, linking against `$(UST_LIBS)`, `libtestutils.la`, and `$(DL_LIBS)`. **Risks/study:** build matrix intentionally exercises archive vs shared-provider resolution; when debugging failures, map each executable to the matching `tp-*` libraries.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main-a.cpp`
**Purpose:** main program for static-archive constructor/provider tests in C++. **Key symbols:** constructor/destructor wrappers using provider `tp_a_c`, global `Obja g_obja_static_archive`, local `Obj`/`Obja` instances, and `tracepoint(tp, main)`. **Deps/integration:** consumes `obj-a.h`, `tp-a.h`, `tp-a_c.h`, and `tp.h`, demonstrating mixed use of base tracepoints plus archive-provided probe/provider pairs. **Risks/study:** confirms archive-linked probes are callable from constructors and object ctors; useful to compare with the shared-library `main.cpp`.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main.cpp`
**Purpose:** shared-library counterpart to `main-a.cpp`. **Key symbols:** constructor/destructor hooks using `tp_so_c`, global `Objso g_objso_shared_library`, local `Obj`/`Objso`, and `tracepoint(tp, main)`. **Deps/integration:** relies on `tp-so.h`, `tp-so_c.h`, `tp.h`, and `obj.h`, specifically testing probe/provider resolution from shared objects. **Risks/study:** compares shared-object registration behavior against static archive behavior; good entry point for shared-provider lifecycle analysis.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main_c-a.c`
**Purpose:** C-only main for static-archive constructor/provider testing. **Key symbols:** `test_constructor_a`, `test_destructor_a`, and `tracepoint(tp, main)`. **Deps/integration:** uses `tp-a_c.h` and `tp.h`, omitting C++ object lifetime coverage. **Risks/study:** isolates plain C constructor/destructor semantics from C++ static initialization noise.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main_c-so.c`
**Purpose:** C-only main for shared-library constructor/provider testing. **Key symbols:** `test_constructor_so`, `test_destructor_so`, and `tracepoint(tp, main)`. **Deps/integration:** uses `tp-so_c.h` plus base `tp.h`; it is the C analogue of the shared-library C++ test. **Risks/study:** useful for separating shared-provider effects from C++ object construction.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj-a.cpp`
**Purpose:** C++ object constructors/destructors that emit tracepoints for both the base provider and the static-archive provider. **Key symbols:** `Obj::{Obj,~Obj}` emit `tp` events; `Obja::{Obja,~Obja}` emit `tp_a` events. **Deps/integration:** binds object lifetime to trace emission through `obj-a.h`, `tp-a.h`, and `tp.h`; used by archive-mode mains/tests. **Risks/study:** constructor/destructor event emission happens inside object lifetime code, so failures here can indicate provider readiness or teardown ordering problems.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj-a.h`
**Purpose:** declarations for two simple RAII test structs used to trigger constructor/destructor tracepoints. **Key symbols:** `struct Obj` and `struct Obja`, each storing `const char *msg`. **Deps/integration:** paired with `obj-a.cpp` and consumed by archive-mode tests. **Risks/study:** interface is intentionally minimal; lifetime semantics matter more than data structure complexity.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj.cpp`
**Purpose:** shared-library-mode C++ lifetime emitters. **Key symbols:** `Obj::{Obj,~Obj}` emit base `tp` events, while `Objso::{Objso,~Objso}` emit `tp_so` events. **Deps/integration:** depends on `obj.h`, `tp-so.h`, and `tp.h`; used by shared-library constructor tests. **Risks/study:** mirrors `obj-a.cpp`, so differences isolate archive-vs-shared provider behavior.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj.h`
**Purpose:** declarations for `Obj` and `Objso`, the shared-library test RAII types. **Key symbols:** both structs store a message pointer and expose ctor/dtor only. **Deps/integration:** consumed by `obj.cpp` and constructor-order test mains. **Risks/study:** bare interface keeps attention on object lifetime, not data handling.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a-define.cpp`
**Purpose:** one-definition unit for static-archive C++ provider metadata. **Key symbols:** `#define TRACEPOINT_DEFINE` before including `tp-a.h`. **Deps/integration:** must be linked with matching provider/probe units so the `tp_a` tracepoints are materialized exactly once. **Risks/study:** classic LTTng split-define/probe pattern; duplicate define units would be problematic.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a-provider.cpp`
**Purpose:** probe-generation unit for static-archive C++ tracepoints. **Key symbols:** `#define TRACEPOINT_CREATE_PROBES` and include of `tp-a.h`. **Deps/integration:** complements `tp-a-define.cpp`; this unit creates probe callsites/registration code. **Risks/study:** keep the DEFINE and CREATE_PROBES roles distinct when tracing symbol ownership.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a.h`
**Purpose:** tracepoint schema for archive-provided C++ constructor/destructor events. **Key symbols:** provider `tp_a`, events `constructor_cplusplus_provider_static_archive` and `destructor_cplusplus_provider_static_archive`, each carrying `const char *msg` as `ctf_string`. **Deps/integration:** includes `<lttng/tracepoint.h>` and `<lttng/tracepoint-event.h>` using the standard multi-read/`TRACEPOINT_INCLUDE` pattern. **Risks/study:** schema is ABI-relevant for event metadata; note that payload shape is just a single string.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a_c-define.c`
**Purpose:** definition unit for archive-provided C tracepoints. **Key symbols:** `TRACEPOINT_DEFINE` + `tp-a_c.h`. **Deps/integration:** paired with `tp-a_c-provider.c`. **Risks/study:** same one-definition pattern as the C++ provider headers.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a_c-provider.c`
**Purpose:** probe-creation unit for archive-provided C tracepoints. **Key symbols:** `TRACEPOINT_CREATE_PROBES`. **Deps/integration:** materializes probe support for `tp_a_c`. **Risks/study:** straightforward generator unit; useful only as part of the linked test matrix.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a_c.h`
**Purpose:** C tracepoint schema for static-archive constructor/destructor events without payloads. **Key symbols:** provider `tp_a_c`, events `constructor_c_provider_static_archive` and `destructor_c_provider_static_archive`, plus `extern "C"` guards. **Deps/integration:** used by both C and C++ callers. **Risks/study:** the closing comment references `_TRACEPOINT_TP_A_H` instead of `_TRACEPOINT_TP_A_C_H`, which is cosmetic; otherwise this is the payload-free archive schema.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so-define.cpp`
**Purpose:** one-definition unit for shared-library C++ tracepoint metadata. **Key symbols:** `TRACEPOINT_DEFINE` with `tp-so.h`. **Deps/integration:** linked into `libtp-so-define.la`. **Risks/study:** same separation-of-roles pattern as archive-mode providers.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so-provider.cpp`
**Purpose:** probe-generation unit for shared-library C++ tracepoints. **Key symbols:** `TRACEPOINT_CREATE_PROBES`. **Deps/integration:** linked into `libtp-so-provider.la`. **Risks/study:** used to validate shared-object registration/loading behavior.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so.h`
**Purpose:** tracepoint schema for shared-library C++ constructor/destructor events with string payloads. **Key symbols:** provider `tp_so`, events `constructor_cplusplus_provider_shared_library` and `destructor_cplusplus_provider_shared_library`. **Deps/integration:** same standard LTTng header structure as `tp-a.h`. **Risks/study:** metadata mirrors archive schema closely, making archive/shared differences mostly a linkage/runtime concern.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so_c-define.c`
**Purpose:** definition unit for shared-library C tracepoints. **Key symbols:** `TRACEPOINT_DEFINE`. **Deps/integration:** pairs with `tp-so_c-provider.c`. **Risks/study:** minimal generator unit.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so_c-provider.c`
**Purpose:** probe-generation unit for shared-library C tracepoints. **Key symbols:** `TRACEPOINT_CREATE_PROBES`. **Deps/integration:** linked into `libtp-so_c-provider.la`. **Risks/study:** minimal; role is purely to instantiate probe support.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so_c.h`
**Purpose:** payload-free C tracepoint schema for shared-library constructor/destructor events. **Key symbols:** provider `tp_so_c` and two zero-argument events. **Deps/integration:** intended for C/C++ inclusion with `extern "C"` guards. **Risks/study:** the guard uses `_cplusplus` instead of `__cplusplus`, so C++ linkage protection will not activate as written; that is the most visible correctness risk in this header.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp.h`
**Purpose:** base tracepoint schema used by the constructor-order test programs. **Key symbols:** many zero-argument events covering across-unit/same-unit and before/after define/provider scenarios, plus string payload events `constructor_cplusplus` and `destructor_cplusplus`. **Deps/integration:** central shared provider name `tp`; other test units emit these events to describe execution order. **Risks/study:** this header encodes the test matrix itself, so event names are the main map for understanding which ordering case each source file exercises.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/uses_heap.cpp`
**Purpose:** compile-time capability probe for `LTTNG_UST_ALLOCATE_COMPOUND_LITERAL_ON_HEAP`. **Key symbols:** return `0` if macro is defined, else `1`. **Deps/integration:** includes `<lttng/ust-compiler.h>` only; likely used by build/test logic as a feature detector. **Risks/study:** no runtime tracing here; interpretation is binary success/failure.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns-tp.c`
**Purpose:** probe-creation unit for namespace inode tracepoints. **Key symbols:** `_LGPL_SOURCE`, `TRACEPOINT_CREATE_PROBES`, include of `gen-ust-events-ns-tp.h`. **Deps/integration:** materializes `tp:tptest` namespace event support. **Risks/study:** standard probe-instantiation role.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns-tp.h`
**Purpose:** schema for namespace-inode tracing. **Key symbols:** provider `tp`, event `tptest(ino_t ns_ino)` with `ctf_integer(ino_t, ns_ino, ns_ino)`. **Deps/integration:** depends on `<sys/types.h>` for `ino_t` and standard LTTng headers. **Risks/study:** very small schema; event payload directly reflects namespace inode identity.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns.cpp`
**Purpose:** test app that emits one group of namespace events, calls `unshare()`, then emits another group from the new namespace, with file-based synchronization hooks. **Key symbols/config:** `opts[]` parsed by `popt`, `get_ns_inum`, `unshare_and_emit_events`, per-namespace `CLONE_NEW*` fallbacks, and sync-path globals like `after_unshare_touch_file_path`. **Deps/integration:** uses `signal-helper.hpp`, `utils.h`, `lttng_gettid()`, `TRACEPOINT_DEFINE` on `gen-ust-events-ns-tp.h`, and Linux namespace syscalls/filesystem layout. **Risks/study:** the fallback `/proc/self/task/...` path format looks inconsistent with the first `/proc/thread-self/ns/%s` path and hard-codes `/net`; also `snprintf(...) >= 0` ignores truncation, so namespace path handling is worth close review.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-tp.c`
**Purpose:** probe-creation unit for the general UST event test schema. **Key symbols:** `_LGPL_SOURCE`, `TRACEPOINT_CREATE_PROBES`, `gen-ust-events-tp.h`. **Deps/integration:** creates probes for the richer event set used by `gen-ust-events.cpp`. **Risks/study:** none beyond normal single-instantiation expectations.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-tp.h`
**Purpose:** main schema stress-test for UST metadata and field encodings. **Key symbols:** enums `tptest_enum` and `tptest_multi_range_enum`; event `tptest` with integer, network-order, array, sequence, string, float, and enum fields; `LTTNG_UST_TRACEPOINT_EVENT` blob variants; terminal `end` event. **Deps/integration:** mixes legacy `TRACEPOINT_EVENT` and newer `LTTNG_UST_TRACEPOINT_EVENT` APIs to exercise metadata generation and payload decoding paths. **Risks/study:** this header is ABI-heavy; when studying failures, map them by field macro family rather than by application logic.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events.cpp`
**Purpose:** configurable event generator for the rich `tp:tptest` schema, with extensive synchronization hooks used by shell tests. **Key symbols/config:** `long_options[]`, `generate_repeating_test_pattern`, booleans `emit_end_event`, `emit_event_with_empty_field_name`, `emit_blob_events`, and per-iteration sync via `create_file`, `wait_on_file`, `delete_file`. **Deps/integration:** includes `signal-helper.hpp`, `utils.h`, `c_string_view`, network byte-order helpers, and defines probes from `gen-ust-events-tp.h`; emits the full field set plus optional blob and empty-field-name events. **Risks/study:** intentionally aborts if positional args remain, which protects older scripts from silent hangs; file-path options are heap-duplicated and freed, so this app is the canonical sync-pattern reference for other testapps.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str-tp.c`
**Purpose:** probe-creation unit for string-rotation event tests. **Key symbols:** `TRACEPOINT_CREATE_PROBES`. **Deps/integration:** instantiates `gen-ust-nevents-str-tp.h`. **Risks/study:** standard probe generator.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str-tp.h`
**Purpose:** simple schema for repeated string events. **Key symbols:** `TRACEPOINT_EVENT(tp, the_string, ...)` carrying loop index, argument index, and string payload. **Deps/integration:** supports `gen-ust-nevents-str.cpp`. **Risks/study:** field type naming is simple enough to use as a minimal string-event baseline.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str.cpp`
**Purpose:** emits `the_string` events repeatedly, cycling through provided strings. **Key symbols:** `count`, `arg_i`, `tracepoint(tp, the_string, i, arg_i, argv[arg_i])`, and `should_quit` handling. **Deps/integration:** uses `signal-helper.hpp` and defines the schema in-process with `TRACEPOINT_DEFINE`. **Risks/study:** usage requires at least one count and two strings (`argc > 3`); negative count exits cleanly without emission.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-tp.c`
**Purpose:** probe-creation unit for the multi-event-count test schema. **Key symbols:** `TRACEPOINT_CREATE_PROBES`. **Deps/integration:** materializes `tptest1` through `tptest5`. **Risks/study:** simple instantiation unit.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-tp.h`
**Purpose:** schema defining five similarly-shaped events (`tptest1`..`tptest5`) for count/throughput-oriented tests. **Key symbols:** repeated integer/array/sequence/string/float field layouts across five event names. **Deps/integration:** consumed by `gen-ust-nevents.cpp`. **Risks/study:** duplicated layouts make it easy to isolate per-event enablement/selection logic from payload-shape issues.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents.cpp`
**Purpose:** configurable generator that emits five events per loop iteration, with the same file-based synchronization hooks as `gen-ust-events.cpp`. **Key symbols/config:** getopt long options for iteration count, waits, and sync files; loop emits `tptest1`..`tptest5` each round. **Deps/integration:** uses `signal-helper.hpp`, `utils.h`, byte-order conversion, and in-process schema definition from `gen-ust-nevents-tp.h`. **Risks/study:** also aborts on positional args; because five events are emitted per iteration, expected trace counts should be reasoned about in multiples of five.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-tracef.cpp`
**Purpose:** test app for `tracef()`-style formatted UST events rather than typed tracepoint schemas. **Key symbols:** `tracef("Test message %d with string \"%s\"", i, str)`, optional initial sync file via local `create_file`, and `should_quit`. **Deps/integration:** uses `<lttng/tracef.h>` and `signal-helper.hpp`, not the tracepoint header macros. **Risks/study:** unlike the other apps, argument parsing is positional and much simpler; this is useful to contrast tracef instrumentation with schema-based probes.

## `sources/lttng-tools/tests/utils/testapp/libbar.c`
**Purpose:** shared-library helper containing an SDT probe call site intended to be reached via `dlopen`/`dlsym`. **Key symbols:** inclusion order `<sys/sdt.h>` before `foobar_provider.h`, exported `bar_function`, and `FOOBAR_TP_IN_DLOPEN()`. **Deps/integration:** participates in `userspace-probe-sdt-binary.c` to test late-loaded probe discovery. **Risks/study:** implementation returns `void`, so compare with the header for ABI consistency.

## `sources/lttng-tools/tests/utils/testapp/libbar.h`
**Purpose:** declaration header for `bar_function`. **Key symbols:** `int bar_function(void);`. **Deps/integration:** included by callers or test code, though the SDT binary uses `dlsym` with a cast instead. **Risks/study:** visible signature mismatch with `libbar.c`’s `void bar_function(void)` is an ABI/interface defect worth noting.

## `sources/lttng-tools/tests/utils/testapp/libdynsym.c`
**Purpose:** tiny shared-library symbol used for userspace ELF symbol/probe tests. **Key symbols:** `dynamic_symbol(int a)` returning `a + a`. **Deps/integration:** pairs with `userspace-probe-elf-binary.c` and exported declaration in `libdynsym.h`. **Risks/study:** intentionally trivial; the point is symbol visibility, not logic.

## `sources/lttng-tools/tests/utils/testapp/libdynsym.h`
**Purpose:** exported declaration for the ELF symbol test helper. **Key symbols:** `LTTNG_EXPORT` and `__attribute__((no_profile_instrument_function))` on `dynamic_symbol`. **Deps/integration:** ensures the symbol is visible and not distorted by profiler instrumentation. **Risks/study:** good reference for how the test suite marks probe-target functions to keep symbol tables predictable.

## `sources/lttng-tools/tests/utils/testapp/libfoo.c`
**Purpose:** shared library with an SDT probe in a regular shared object and a second overridable function. **Key symbols:** `FOOBAR_TP_IN_SHARED_OBJECT()` in `foo_function`, empty `overridable_function`, `LTTNG_EXPORT`, and the “include `sdt.h` first” comment. **Deps/integration:** used by `userspace-probe-sdt-binary.c`, with `overridable_function` designed to be replaced by `LD_PRELOAD`ed `libzzz`. **Risks/study:** compare with header signatures; probe inclusion-order comment matters for semaphore generation behavior.

## `sources/lttng-tools/tests/utils/testapp/libfoo.h`
**Purpose:** header for `foo_function` and `overridable_function`. **Key symbols:** declares `int foo_function(void);` and `void overridable_function(void);`. **Deps/integration:** consumed by the SDT test binary. **Risks/study:** `foo_function`’s declared return type conflicts with `libfoo.c`’s `void foo_function(void)`.

## `sources/lttng-tools/tests/utils/testapp/libzzz.c`
**Purpose:** preloadable override library whose `overridable_function` emits an alternate SDT probe. **Key symbols:** `FOOBAR_TP_IN_LDPRELOAD()`. **Deps/integration:** meant to replace `libfoo`’s empty `overridable_function` in `userspace-probe-sdt-binary.c`. **Risks/study:** useful for studying symbol interposition effects on probe resolution.

## `sources/lttng-tools/tests/utils/testapp/libzzz.h`
**Purpose:** declarations associated with the preload override library. **Key symbols:** `int bar_function(void);` and `void overridable_function(void);`. **Deps/integration:** only `overridable_function` matches the implementation here. **Risks/study:** stray `bar_function` declaration is inconsistent with file purpose and with no implementation shown.

## `sources/lttng-tools/tests/utils/testapp/sema.c`
**Purpose:** emits an SDT probe guarded by a semaphore. **Key symbols:** deliberate reversed include order (`foobar_provider.h` before `<sys/sdt.h>`) and `FOOBAR_TP_WITH_SEMAPHORE()`. **Deps/integration:** called from `userspace-probe-sdt-binary.c` to exercise semaphore-protected SDT handling. **Risks/study:** inclusion order is the whole point here; changing it alters generated probe semantics.

## `sources/lttng-tools/tests/utils/testapp/sema.h`
**Purpose:** declaration for the semaphore-probe helper. **Key symbols:** `void sema_function(void);`. **Deps/integration:** consumed by the SDT test binary. **Risks/study:** trivial interface.

## `sources/lttng-tools/tests/utils/testapp/signal-helper.hpp`
**Purpose:** header-only SIGTERM handling utility for long-running test apps. **Key symbols:** `static volatile int should_quit`, `sighandler`, `set_signal_handler()`. **Deps/integration:** included by multiple test apps that poll `should_quit` in emission loops. **Risks/study:** because `should_quit` is `static` in a header, each translation unit gets its own copy; that is fine for single-TU mains but would not share state across TUs.

## `sources/lttng-tools/tests/utils/testapp/test_class.cpp`
**Purpose:** simple C++ class implementation used by C++ ELF/userspace-probe tests. **Key symbols:** constructor initializes `test_member = 1`; `test_method()` increments it. **Deps/integration:** paired with `test_class.hpp` and called from `userspace-probe-elf-cxx-binary.cpp`. **Risks/study:** behavior is intentionally minimal; probe tests care about symbol/method presence.

## `sources/lttng-tools/tests/utils/testapp/test_class.hpp`
**Purpose:** declaration of the simple C++ test class. **Key symbols:** `test_class`, `test_method()` marked `no_profile_instrument_function`, and `volatile int test_member`. **Deps/integration:** used to provide a C++ method symbol target in probe tests. **Risks/study:** `volatile` keeps the member observable and discourages optimization away.

## `sources/lttng-tools/tests/utils/testapp/userspace-probe-elf-binary.c`
**Purpose:** small ELF binary exposing probe-targetable function symbols and calling an exported shared-library symbol. **Key symbols:** global `volatile int not_a_function`, `test_function()` marked `noinline` and `no_profile_instrument_function`, call to `dynamic_symbol(42)`. **Deps/integration:** consumes `libdynsym.h`; designed for userspace ELF probe attachment rather than tracing logic itself. **Risks/study:** the global is intentionally not a function, useful when testing symbol selection/validation.

## `sources/lttng-tools/tests/utils/testapp/userspace-probe-elf-cxx-binary.cpp`
**Purpose:** C++ ELF probe target binary exposing both a free function and a class method. **Key symbols:** `test_cxx_function()`, `test_class my_test_class`, and call to `my_test_class.test_method()`. **Deps/integration:** depends on `test_class.hpp`; complements the C ELF binary by adding C++ symbol naming/method resolution. **Risks/study:** method is marked in the header to avoid profiling instrumentation noise.

## `sources/lttng-tools/tests/utils/testapp/userspace-probe-sdt-binary.c`
**Purpose:** integration binary exercising several SDT scenarios: in-binary probes, probe arguments, probe calls in linked shared objects, `dlopen`ed objects, `LD_PRELOAD` override, and semaphore-protected probes. **Key symbols:** `FOOBAR_TP1`, `FOOBAR_TP2`, `FOOBAR_TP_WITH_ARG(42)`, `foo_function()`, `dlopen("libbar.so")`, `overridable_function()`, `sema_function()`. **Deps/integration:** ties together `foobar_provider.h`, `libfoo.h`, `sema.h`, and dynamic loader APIs. **Risks/study:** assumes `libbar.so` is loadable at runtime and casts `dlsym` to `void (*)(void)`; this binary is the central SDT behavior exerciser.

## `sources/lttng-tools/tests/utils/utils.cpp`
**Purpose:** shared test helpers for timing and file-based synchronization. **Key symbols:** `elapsed_time_ns`, `usleep_safe` with EINTR handling and monotonic clock accounting, `create_file`, `delete_file`, `wait_on_file` polling every 10 ms. **Deps/integration:** used broadly by UST test apps and shell scripts to coordinate state transitions. **Risks/study:** `wait_on_file` is a polling loop, so tests trade simplicity for latency/CPU wakeups; `usleep_safe` is the more careful timing primitive.

## `sources/lttng-tools/tests/utils/utils.h`
**Purpose:** C/C++ header for the shared test utility functions and a portable `PERROR_NO_LOGGER` macro. **Key symbols:** declarations for sleep/file helpers and two `strerror_r` macro variants keyed on glibc/XSI behavior. **Deps/integration:** exported to many test apps and wrapped in `extern "C"`. **Risks/study:** macro bodies use `errno`, `fprintf`, and `strerror_r` without including their headers here, so consumers rely on prior/transitive includes.

## `sources/lttng-tools/tests/utils/utils.sh`
**Purpose:** large shell helper library that drives the LTTng test suite: daemon lifecycle, session/channel/event management, trace validation, sync waiting, path validation, and miscellaneous environment setup. **Key symbols/config:** `LTTNG_*_PATH` resolution, default timeouts, `cleanup`/`full_cleanup`, `lttng_pgrep`, many `start_*`, `stop_*`, `enable_*`, `validate_trace*`, and trace-path assertion helpers. **Deps/integration:** sourced by test scripts, depends on built binaries, TAP helpers, `babeltrace2`, system tools, and environment variables like `LTTNG_TEST_LOG_DIR`. **Risks/study:** this is operational glue, not just helpers; when analyzing tests, treat it as the control plane for spawning daemons, asserting traces, and managing race-prone sync behavior.

## `sources/lttng-tools/tests/utils/warn_processes.sh`
**Purpose:** preflight script that aborts test runs if potentially conflicting LTTng or `gen-ust-*` processes are already running. **Key symbols/config:** `PGREP`, opt-out env var `LTTNG_TOOLS_TESTS_DISABLE_WARN_LTTNG_PROCESSES`, colored error output, and suggested `kill -9` command. **Deps/integration:** intended to be run before the suite to reduce flakiness from leftover processes. **Risks/study:** uses some unquoted shell variables (`[ -z $PGREP ]`, `x$VAR`) in old-school style; functionally simple but intentionally conservative.

## `sources/lttng-tools/tests/utils/xml-utils/common.hpp`
**Purpose:** small C++ RAII layer around libxml parser/document lifetime. **Key symbols:** `parser_ctx_uptr`, `doc_uptr`, and `global_parser_context` that calls `xmlInitParser()`/`xmlCleanupParser()`. **Deps/integration:** shared by `pretty_xml.cpp` and included by `extract_xml.cpp`; depends on `common/make-unique-wrapper.hpp` for deleter generation. **Risks/study:** comment states only one `global_parser_context` should exist per process, which matters when composing further libxml utilities.

## `sources/lttng-tools/tests/utils/xml-utils/extract_xml.cpp`
**Purpose:** CLI utility that evaluates an XPath against an XML file and prints matching node content, optionally with node names or existence-only semantics. **Key symbols/config:** `print_xpath_nodes`, `register_lttng_namespace`, `extract_xpath`, flags `-v` and `-e`, and `DEFAULT_LTTNG_MI_NAMESPACE`. **Deps/integration:** uses libxml parser and XPath APIs plus LTTng’s MI namespace constant; supports test scripts through `utils.sh`’s `XML_EXTRACT`. **Risks/study:** it manually calls `xmlInitParser/xmlCleanupParser` instead of using the RAII helper, and it rejects namespace declaration nodes outright while still registering the LTTng namespace for XPath evaluation.

## `sources/lttng-tools/tests/utils/xml-utils/pretty_xml.cpp`
**Purpose:** pretty-printer for XML read from stdin. **Key symbols:** `global_parser_context`, parser/doc `unique_ptr`s, and `xmlDocFormatDump(stdout, doc.get(), 1)`. **Deps/integration:** used by shell tests to normalize MI XML before diffing. **Risks/study:** very small and clean; main failure mode is invalid XML input on stdin.

## `sources/lttng-tools/tests/utils/xml-utils/validate_xml.cpp`
**Purpose:** validates an XML file against an XSD schema. **Key symbols:** `validation_ctx`, `xml_error_handler`, `init_validation_ctx`, `validate_xml`, and command-level return codes. **Deps/integration:** used from `utils.sh` via `MI_VALIDATE_BIN` to assert MI XML correctness; depends on libxml schema APIs and LTTng error constants. **Risks/study:** mixes LTTng negative error codes during setup with local `CMD_ERROR`/`CMD_SUCCESS` at the CLI boundary, so callers mainly get non-zero vs zero semantics.

## `sources/lttng-tools/tests/vendor/Makefile.am`
**Purpose:** packages vendored third-party test assets into distributions. **Key symbols:** `EXTRA_DIST = $(srcdir)/ctypeslib2/* REUSE.toml`. **Deps/integration:** Automake-only packaging metadata; no build rules here. **Risks/study:** vendor tree is carried for distribution completeness, not native build integration.

## `sources/lttng-tools/tests/vendor/REUSE.toml`
**Purpose:** REUSE metadata for the vendored `ctypeslib2` subtree. **Key symbols:** aggregate annotation for `ctypeslib2/**` with MIT licensing and copyright attribution. **Deps/integration:** compliance/documentation artifact. **Risks/study:** useful when separating upstream-vendored code from project-native code.

## `sources/lttng-tools/tests/vendor/ctypeslib2/.github/FUNDING.yml`
**Purpose:** upstream GitHub funding metadata. **Key symbols:** `github: trolldbois`. **Deps/integration:** no effect on local build/tests. **Risks/study:** administrative only.

## `sources/lttng-tools/tests/vendor/ctypeslib2/.github/workflows/ctypeslib-linux.yml`
**Purpose:** upstream CI workflow for building, testing, and publishing coverage for the vendored Python package across OS/Python/clang matrices. **Key symbols/config:** build artifact job, matrix over `ubuntu/macos/windows`, Python `3.10`-`3.13`, clang `17`-`19`, dynamic library path setup per OS, and Coveralls parallel jobs. **Deps/integration:** not consumed by Automake, but documents expected upstream test environment for `ctypeslib2`. **Risks/study:** useful as provenance for the vendored subtree; note that it builds a test shared library and installs the built wheel before running unittests.

## `sources/lttng-tools/tests/vendor/ctypeslib2/.github/workflows/release.yml`
**Purpose:** upstream release workflow that builds distributions and publishes to PyPI on GitHub release publication. **Key symbols/config:** `python -m build`, `twine check`, artifact upload, and trusted publishing via `pypa/gh-action-pypi-publish`. **Deps/integration:** packaging metadata only. **Risks/study:** establishes the vendored package’s release pipeline, not the LTTng test suite’s.

## `sources/lttng-tools/tests/vendor/ctypeslib2/MANIFEST.in`
**Purpose:** Python package manifest for vendored `ctypeslib2`. **Key symbols:** includes README/license/requirements, `ctypeslib` sources, experimental docs, and test C/C++/header assets. **Deps/integration:** used by Python packaging tooling, not by Automake directly. **Risks/study:** confirms tests and templates are intended to ship with the package.

## `sources/lttng-tools/tests/vendor/ctypeslib2/atom.mk`
**Purpose:** Alchemy/Atom build integration for installing `ctypeslib` and generating Python bindings from C headers/libraries. **Key symbols/config:** `LOCAL_COPY_FILES`, `pybinding-macro`, `clang2py.py` invocation, extraction of include/flag data from `.objects.flags`, and target-arch handling. **Deps/integration:** bridges build-system metadata into generated Python wrapper code. **Risks/study:** this file is ABI/tooling relevant because it computes clang arguments, library lists, and architecture mapping for binding generation.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/__init__.py`
**Purpose:** package bootstrap that locates and configures libclang for the Python bindings/codegen stack. **Key symbols:** `__find_clang_libraries`, `clang_version`, `clang_py_version`, `__configure_clang_cindex`, and exported `translate` / `translate_files`. **Deps/integration:** depends on `clang.cindex`, `ctypeslib.codegen.codegenerator`, and `importlib.metadata`; tries `CLANG_LIBRARY_PATH` first, then platform-specific library guesses. **Risks/study:** the package is strict about importing python-clang but soft about missing libclang; version skew only warns, which is important when debugging generated-binding mismatches.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/clang2py.py`
**Purpose:** CLI entry point that turns C headers into Python ctypes wrappers using the vendored codegen stack. **Key symbols/config:** `Input`/`Output` context managers, `_make_parser`, kind filtering (`acdefmstu`), library/module/regex/symbol options, and `main()` calling `translate_files`. **Deps/integration:** layers argparse and file handling around `ctypeslib.codegen`; used by `atom.mk` for generated bindings. **Risks/study:** in `Input.__init__`, stdin-backed temp files are stored in a local `_stdin` variable instead of `self._stdin`, so cleanup on `__exit__` will not remove them.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/__init__.py`
**Purpose:** package marker for the codegen submodule. **Key symbols:** none beyond package existence. **Deps/integration:** enables imports like `ctypeslib.codegen.*`. **Risks/study:** no logic here.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/clangparser.py`
**Purpose:** parses libclang ASTs into an internal typed-description graph for later Python code generation. **Key symbols:** `Clang_Parser`, `ctypes_typename`/`ctypes_sizes`, `parse`, `parse_string`, `start_element`, `register`, `make_ctypes_convertor`, `get_result`, and delegation to `cursorhandler` / `typehandler`. **Deps/integration:** depends heavily on `clang.cindex`, `typedesc`, `util`, and handler modules; serves as the semantic front-end for `codegenerator.py`. **Risks/study:** location filtering can skip included declarations, and translation-unit diagnostics above warning severity raise `InvalidTranslationUnitException`, so parser failure semantics are intentionally strict.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/codegenerator.py`
**Purpose:** renders the typed-description graph into executable Python ctypes wrapper code. **Key symbols:** `Generator`, `CodeTranslator`, `type_name`, handlers for `Typedef`, `Macro`, `Structure`, `Function`, `Enumeration`, dynamic library loading via `_libraries`/`_stdcall_libraries`, and public `translate` / `translate_files`. **Deps/integration:** consumes parser output from `clangparser.py`, typedesc nodes, and `Library` symbol lookups; this is the backend used by `clang2py.py`. **Risks/study:** codegen manages record head/body dependency ordering explicitly, so debugging incorrect struct output should start with `StructureHead`/`StructureBody` and undeclared dependency resolution.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/config.py`
**Purpose:** configuration object that maps CLI options into codegen/parser behavior. **Key symbols:** `CodegenConfig`, type-kind table `_type_table`, `parse_options`, module preload handling, clang option synthesis, and `cross_arch` property. **Deps/integration:** used by `clang2py.py` and `codegenerator.py`; on macOS it tries `xcrun --show-sdk-path` to seed the sysroot. **Risks/study:** macOS setup raises a runtime error if Xcode command-line tools are missing, and `cross_arch` is inferred by searching for `-target` in the flattened clang option string.
