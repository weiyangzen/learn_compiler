## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondDisableEventCommand.java`
Parses a disable-event command payload into `eventName` and forwards it through `ILttngTcpClientListener.eventDisabled()`. Key integration points are `SessiondCommand`, `LttngAgentResponse`, and the protocol charset inherited from the base class; risk/study note: `ByteBuffer` endianness is set but unused, and `trim()` removes surrounding whitespace as well as padding/NULs.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondEnableAppContextCommand.java`
Parses two protocol strings, `retrieverName` then `contextName`, validates both, and calls `agent.appContextEnabled(...)`. It depends on `SessiondCommand.readNextString()` and the listener contract; risk/study note: invalid framing only yields a generic failure response, so protocol debugging must happen below this layer.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondEnableEventCommand.java`
Decodes enable-event protocol state: `logLevel`, `logLevelType`, fixed-width 256-byte `eventName`, and a trailing filter string, then constructs an `EventRule`. It bridges sessiond commands to the session/filter model via `LogLevelSelector` and `EventRule`; risk/study note: event names are protocol-width sensitive and `trim()` can collapse intentional trailing spaces.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondListLoggersCommand.java`
Implements the “list registered loggers/events” request by pulling `agent.listAvailableEvents()` and serializing a response header plus NUL-terminated strings. Important ABI details are big-endian header fields and `SIZE = 12`; risk/study note: payload sizing depends on charset byte length, so any charset mismatch with the peer breaks framing.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/ContextInfoManager.java`
Singleton registry for `IContextInfoRetriever` instances plus JNI-side provider references, loading `liblttng-ust-context-jni.so` on first use. It integrates Java application context providers with native UST through `LttngContextApi.registerProvider("$app." + retrieverName)`; risk/study note: synchronization keeps `ConcurrentHashMap` and `HashMap` in sync, but listener code must respect name validation and explicit unregistering.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/ContextInfoSerializer.java`
Defines the Java-side ABI for application contexts: 13-byte fixed entries plus a variable strings buffer, then queries retrievers and serializes values before JNI handoff. Important symbols are `DataType`, `ENTRY_LENGTH`, `UST_APP_CTX_PREFIX`, and `SerializedContexts`; risk/study note: this layout must match `struct lttng_ust_jni_ctx_entry` exactly, and strings use `writeChar('\0')`, which writes two zero bytes despite comments describing 1-byte C-string terminators.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/IContextInfoRetriever.java`
Minimal application extension point: `retrieveContextInfo(String key)` returns an arbitrary object to be serialized into UST context data. Its integration role is purely API-facing through `ContextInfoManager`; study note: supported runtime types are effectively constrained by `ContextInfoSerializer`.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/LttngContextApi.java`
Declares the JNI boundary for registering and unregistering UST context providers from Java. It exists solely to pair with generated JNI headers and `lttng_ust_context.c`; risk/study note: returned `long` is a native pointer token and must only be reused for `unregisterProvider`.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/filter/FilterChangeNotifier.java`
Singleton refcounting hub for enabled `EventRule`s and `IFilterChangeListener`s. It integrates agent session state with application callbacks, coalescing duplicate rules across sessions; risk/study note: callbacks run synchronously under `synchronized` methods, so slow or re-entrant listeners can stall state propagation.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/filter/IFilterChangeListener.java`
Public callback interface for rule add/remove notifications. It is the application-facing endpoint for `FilterChangeNotifier`; study note: the documentation explicitly warns that callbacks are serialized on one thread and must not block.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/session/EventRule.java`
Immutable value object carrying `eventName`, `LogLevelSelector`, and `filterString`, with equality/hash semantics used by filter refcounting. It integrates command parsing with rule management; risk/study note: `toString()` assumes `logLevelSelector` is non-null.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/session/LogLevelSelector.java`
Encodes protocol log-level semantics through `LogLevelType` and `matches(int targetLogLevel)`. This is the shared rule logic used by event enabling/filtering across Java agents; risk/study note: invalid protocol integers throw immediately via `fromValue()`.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/utils/LttngUstAgentLogger.java`
Tiny debug logger gated by `LTTNG_UST_DEBUG` presence at class initialization time. It provides optional stderr diagnostics for Java agent internals; study note: enabling/disabling after class load has no effect because `LOGGING_ENABLED` is static final.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/Makefile.am`
Automake rules for the JUL Java agent jar and JNI header generation. Key configuration is the dependency on `lttng-ust-agent-common.jar`, jar symlink management, and the `javah` vs `javac -h` branch; study note: JNI header output lands in `../../jni/jul`.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngJulAgent.java`
JUL-specific `AbstractLttngAgent` that enumerates accessible logger names by traversing `LogManager` and checking handler inheritance. Its integration role is sessiond-facing event discovery for the JUL domain; risk/study note: “available” means “has an `LttngLogHandler` somewhere in the logger ancestry,” not “currently emitting.”

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngJulApi.java`
JNI declarations for JUL trace emission, with and without serialized application context arrays. It couples Java handler code to `lttng_ust_jul.c`; study note: the no-context method is retained as a deprecated compatibility entry point.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngLogHandler.java`
A `java.util.logging.Handler` that loads the JUL and context JNI libraries, registers with the agent, checks `isEventEnabled`, serializes enabled app contexts, and emits tracepoints. Important symbols are `eventCount`, `FORMATTER`, `LttngJulApi.tracepointWithContext(...)`, and the shared-library names; risk/study note: publish-time context serialization runs on the logging path and adds per-record overhead.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/Makefile.am`
Build script for the Log4j 1.x agent jar and generated JNI header. It mirrors the JUL build shape with a different package path and header output directory; study note: the native library is shared with log4j2 at the JNI layer.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLog4jAgent.java`
Log4j 1.x `AbstractLttngAgent` implementation that enumerates current loggers and reports those reachable via an `LttngLogAppender` in the category ancestry. Its integration role is event listing for sessiond in the LOG4J domain; study note: only currently-instantiated loggers from `LogManager.getCurrentLoggers()` are considered.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLog4jApi.java`
JNI declarations for Log4j 1.x tracepoints, carrying message, source location, timestamp, level, thread, and optional context arrays. It binds the Java appender to `lttng_ust_log4j.c`; study note: the trace schema uses log4j1 integer levels as API-visible values.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLogAppender.java`
AppenderSkeleton-based bridge from Log4j 1.x events to UST. It loads JNI libraries, registers with the shared agent, converts `LocationInformation` line numbers, serializes app contexts, and calls `tracepointWithContext`; risk/study note: invalid line numbers collapse to `-1`, and per-event source lookup/context serialization are on the hot path.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/Makefile.am`
Automake rules for the Log4j 2.x jar, including the `PluginProcessor` annotation processor and packaging of `META-INF` plugin metadata. JNI header generation still targets the shared `jni/log4j` tree; study note: `clean-local` removes generated `META-INF`, which is required for runtime plugin discovery.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLog4j2Agent.java`
Shared agent implementation used for both native LOG4J2 and log4j1-compat domains. It walks `LoggerContext`s via `Log4jContextFactory`/`ContextSelector` and reports loggers whose appender chain includes `LttngLogAppender`; risk/study note: custom `LoggerContextFactory` implementations are explicitly unsupported and only log an error.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLog4j2Api.java`
Single JNI entry for Log4j 2.x trace emission, including serialized contexts and a `log4j1Compat` switch. It exists to let one native path target two tracepoint schemas; study note: compatibility mode is chosen at emission time, not build time.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLogAppender.java`
Log4j 2 plugin appender that loads JNI, chooses agent domain (`LOG4J` or `LOG4J2`), registers itself, and emits tracepoints with optional log4j1 level compatibility. Important integration points are `@Plugin`, `@PluginFactory`, `Property.EMPTY_ARRAY`, and `ContextInfoSerializer`; risk/study note: plugin configuration errors are reported through Log4j status logging and result in a null appender, which can silently disable tracing if configs are not validated.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/Makefile.am`
Top-level JNI subdir selection for Java-agent native code. The build is feature-gated by `ENABLE_JAVA_AGENT_WITH_JUL` and `ENABLE_JAVA_AGENT_WITH_LOG4J_COMMON`; study note: `common` is always built because context support underpins the Java agents.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/Makefile.am`
Build rules for `liblttng-ust-context-jni.la`, the common JNI/context-provider bridge. Dependencies are JNI headers plus `liblttng-ust.la`; study note: the generated `org_lttng_ust_agent_context_LttngContextApi.h` is treated as `nodist` source.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/lttng_ust_context.c`
Native half of Java application-context support: registers UST context providers, keeps provider state, exposes TLS-backed lookup of serialized context arrays, and implements `get_size`, `record`, and `get_value` callbacks. It depends on the packed ABI shared with `ContextInfoSerializer`, UST context-provider APIs, and thread-local `lttng_ust_context_info_tls`; risk/study note: callback lookup is linear by context name, and `get_size_cb()` computes alignment from the original `offset` rather than cumulative written size, which is worth verifying against ring-buffer expectations.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/lttng_ust_context.h`
Internal header defining the TLS carrier for current JNI context entry/string arrays. Its integration role is to let backend-specific JNI tracepoint code hand data to provider callbacks in `lttng_ust_context.c`; study note: the ABI assumes the TLS points at Java-owned arrays for the duration of one tracepoint call only.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/Makefile.am`
Build rules for `liblttng-ust-jul-jni.la`, linking both core UST and the common context JNI library. It depends on generated JUL JNI headers and the JUL tracepoint source/header pair; study note: the context JNI dependency means JUL always emits through the same app-context mechanism as log4j backends.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/lttng_ust_jul.c`
JNI bridge for JUL events. It converts Java strings/byte arrays to native pointers, temporarily stores context arrays in TLS, calls `lttng_ust_tracepoint(lttng_jul, event, ...)`, then clears TLS and releases JNI resources; risk/study note: all JNI string/array accesses assume success and do not guard against NULL returns from the JVM.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/lttng_ust_jul.h`
Tracepoint-provider definition for JUL-emitted events. It fixes the event schema (`msg`, `logger_name`, source class/method, `millis`, `log_level`, `thread_id`) that the JNI bridge writes into CTF; study note: provider/event names are ABI-significant for tooling and filters.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/Makefile.am`
Shared JNI library build for Log4j 1.x and 2.x backends. Feature flags decide whether `lttng_ust_log4j.c` and/or `lttng_ust_log4j2.c` plus their generated headers are included; study note: both backends share one `.la`, so schema compatibility is handled in code rather than via separate DSOs.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`
JNI bridge for Log4j 1.x, structurally parallel to the JUL bridge but with location and thread metadata. It stores app-context arrays in TLS, emits `lttng_log4j:event`, then releases JNI resources; risk/study note: the “deprecated” no-context entry point remains exported for older Java-side callers.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2.c`
JNI bridge for Log4j 2.x plus log4j1-compat mode. Important symbols are the exact loglevel maps, `loglevel_2x_to_1x()`, and the `log4j1Compat` switch deciding between `lttng_log4j:event` and `lttng_log4j2:event`; risk/study note: nonstandard log4j2 levels are bucketed to the nearest standard log4j1 level for compatibility, which loses precision.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2_tp.c`
Compilation unit that materializes the Log4j 2 tracepoint provider from its header macros. Its role is purely probe generation; study note: schema changes happen in the header, not here.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2_tp.h`
Tracepoint-provider definition for native Log4j 2 events, preserving log4j2 integer levels. It defines the CTF field layout consumed by tooling and by compatibility decisions in the JNI bridge; study note: this provider exists specifically to avoid forcing all log4j2 users through log4j1 level semantics.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j_tp.c`
Compilation unit that instantiates the Log4j 1.x tracepoint provider. It is the concrete probe definition behind both native log4j1 Java emitters and log4j2 compatibility mode.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j_tp.h`
Tracepoint-provider definition for Log4j 1.x semantics. The event schema includes message, logger, source location, timestamp, integer log level, and thread name; study note: tools expecting the historical Java agent ABI should key off this provider.

## `sources/lttng-ust/src/lib/lttng-ust-java/LTTngUst.c`
Native implementation of the simple `org.lttng.ust.LTTngUst` API: it converts Java strings and emits one of five fixed tracepoint variants. Integration is straightforward JNI-to-tracepoint dispatch through provider `lttng_ust_java`; risk/study note: user-supplied event “name” is payload data, not the actual CTF event name.

## `sources/lttng-ust/src/lib/lttng-ust-java/Makefile.am`
Build rules for the generic Java tracepoint jar and its JNI library. Important configuration includes generated JNI headers, `.build` as `JAVAROOT`, and `javah` vs `javac -h` handling; study note: the jar only packages the Java facade class, while native tracepoint definitions live in the shared library.

## `sources/lttng-ust/src/lib/lttng-ust-java/lttng_ust_java.h`
Tracepoint-provider definition for the generic Java API, with fixed event kinds `int_event`, `int_int_event`, `long_event`, `long_long_event`, and `string_event`. This is the ABI that explains why `LTTngUst.java` documents event names as payload rather than schema names.

## `sources/lttng-ust/src/lib/lttng-ust-java/org/lttng/ust/LTTngUst.java`
Public Java API for generic UST tracepoints. It exposes `init()` plus five native methods and documents the schema limitation imposed by the C tracepoint declarations; risk/study note: callers must explicitly `init()` before using any native method.

## `sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/Makefile.am`
Automake rules for the malloc/calloc/free interposition wrapper library. Key integration is linkage against `liblttng-ust.la` and `$(DL_LIBS)` for `RTLD_NEXT` symbol resolution; study note: the wrapper tracks the main library soname for co-installability.

## `sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/lttng-ust-malloc.c`
Allocator interposition layer that resolves real libc allocators lazily, avoids recursion with an `initial-exec` TLS guard plus a static bootstrap allocator, and emits tracepoints for `malloc/free/calloc/realloc/memalign/posix_memalign`. Important symbols are `cur_alloc`, `static_calloc_buf`, `lookup_all_symbols()`, and `lttng_ust_libc_wrapper_malloc_ctor()`; risk/study note: bootstrap allocation exhaustion aborts the process, and the static `posix_memalign` path returns `0` even on invalid alignment, which is only acceptable because it is an internal bootstrap fallback.

## `sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/ust_libc.h`
Tracepoint-provider definition for the libc wrapper. It fixes the event schemas and preserves caller IP as an unused field controlled by `LTTNG_UST_TP_IP_PARAM`; study note: pointer fields are emitted in hex form, which matters for downstream analysis tooling.

## `sources/lttng-ust/src/lib/lttng-ust-pthread-wrapper/Makefile.am`
Build script for the pthread mutex wrapper library. It links against UST and `dl` for symbol interposition; study note: unlike the libc wrapper, there is no extra README/run script packaging here.

## `sources/lttng-ust/src/lib/lttng-ust-pthread-wrapper/lttng-ust-pthread.c`
Interposes `pthread_mutex_lock/trylock/unlock`, lazily resolves the real symbols with `dlsym(RTLD_NEXT, ...)`, and traces request/acquire/release points while suppressing recursion with thread-local `thread_in_trace`. Its integration role is lock-behavior instrumentation; risk/study note: symbol resolution is ad hoc and not protected by a once primitive, so initialization races are worth auditing.

## `sources/lttng-ust/src/lib/lttng-ust-pthread-wrapper/ust_pthread.h`
Tracepoint-provider definition for the pthread wrapper. It defines separate events for lock request, acquisition result, trylock result, and unlock result; study note: mutex addresses are the primary correlation key.

## `sources/lttng-ust/src/lib/lttng-ust-python-agent/Makefile.am`
Build rules for the Python-agent tracepoint provider library. It always builds the native provider independently of Python package availability and links against `liblttng-ust.la`; study note: the soname intentionally follows the main library versioning scheme.

## `sources/lttng-ust/src/lib/lttng-ust-python-agent/lttng_ust_python.c`
Tiny native entry point exposing `py_tracepoint(...)`, which simply forwards logging fields into `lttng_python:event`. It is the minimal native backend expected by the Python-side agent code not shown here; study note: there is no filtering or context logic in this layer.

## `sources/lttng-ust/src/lib/lttng-ust-python-agent/lttng_ust_python.h`
Tracepoint-provider definition for Python logging events. The schema captures formatted time, message, logger/function, line, level, thread id, and thread name; study note: integer fields are declared as unsigned in the CTF fields even though the function signature uses `int`.

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/Makefile.am`
Build rules for `liblttng-ust-tracepoint.la`, the tracepoint registration/runtime core. It includes `tracepoint-weak-test.c` specifically to validate weak hidden symbol behavior at runtime and links against common/URCU support; study note: `-no-undefined` and versioned ABI make this a central stable runtime component.

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint-weak-test.c`
Auxiliary compile unit declaring weak hidden symbols and returning their addresses for comparison. Its sole role is supporting `check_weak_hidden()` in the main tracepoint runtime; study note: this is a portability sanity check, not tracing logic.

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint.c`
Core tracepoint runtime: maintains hash tables of registered tracepoints and callsites, updates probe arrays under a mutex, frees old probe arrays after RCU grace periods, detects incompatible older soname ABIs, registers/unregisters instrumented modules, and exposes destructor-control wrappers. Important symbols include `tracepoint_table`, `callsite_table`, `tracepoint_mutex`, `lttng_ust_tracepoint_provider_register/unregister`, `lttng_ust_tracepoint_module_register/unregister`, and the release queues; risk/study note: signature mismatches only warn and disable attachment, global locking can become a contention point, and disabling destructors intentionally leaks runtime state until process exit.

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint.h`
Internal header for the tracepoint runtime. It declares `struct tracepoint_lib`, hidden register/unregister/update helpers, and the weak-symbol test accessors; study note: consumers are internal libraries, not public application code.

## `sources/lttng-ust/src/lib/lttng-ust.pc.in`
Pkg-config template for consumers of the UST userspace tracer. It exposes the install prefix, include path, and required libs `-llttng-ust -llttng-ust-common -ldl`; study note: `Requires:` is empty, so transitive dependencies are mostly encoded in `Libs`.

## `sources/lttng-ust/src/lib/lttng-ust/Makefile.am`
Core `liblttng-ust.la` build manifest. It shows the library’s major subsystems: ABI/comm handling, bytecode/filtering, context providers, events/session management, state dump, tracef/tracelog, counters/hash tables, and optional perf support; study note: this file is the quickest map of which implementation units belong to the runtime core.

## `sources/lttng-ust/src/lib/lttng-ust/bytecode.h`
ABI-sensitive definitions for filter/capture bytecode instructions and immediate operand layouts. Important symbols are the packed operand structs (`field_ref`, `get_symbol`, literals, ops) and `enum bytecode_op`; risk/study note: opcode numbering is part of the runtime/tooling contract and must remain stable across compiler/interpreter/validator code.

## `sources/lttng-ust/src/lib/lttng-ust/context-internal.h`
Internal context-management API for the UST core. It declares creation, append, lookup, reset, and builtin-context attachment functions plus app-context/provider entry points; study note: the long list of `*_reset` and `lttng_add_*_to_ctx` functions maps directly to supported context fields.

## `sources/lttng-ust/src/lib/lttng-ust/context-provider-internal.h`
Internal hook for setting event-notifier-group context providers. It exposes the callback trio (`get_size`, `record`, `get_value`) in the same shape used by other context-provider APIs; study note: this is a narrow bridge between generic context infrastructure and notifier-specific plumbing.

## `sources/lttng-ust/src/lib/lttng-ust/event-notifier-notification.c`
Implements event-notifier notification emission with capture serialization to MessagePack and atomic nonblocking delivery over a pipe. Important pieces are `CAPTURE_BUFFER_SIZE` bound to `PIPE_BUF`, `notification_init/send`, capture handlers for enum/sequence/blob, and `record_error()`; risk/study note: probe-path code avoids dynamic allocation, drops to nil captures on serialization failure/space pressure, and aborts on unexpected write errors while only counting `EAGAIN` as a recoverable delivery failure.

## `sources/lttng-ust/src/lib/lttng-ust/events.h`
Internal umbrella header declaring core event/session/channel/enabler/notifier/context/ABI functions. It is the main integration surface between UST subsystems such as session management, bytecode linking, counters, probe lists, and app contexts; study note: many functions are hidden-visibility internal APIs rather than stable public entry points.

## `sources/lttng-ust/src/lib/lttng-ust/futex.c`
Portable futex compatibility implementation used when native futex support is absent or unsuitable. It provides a condition-variable based non-async path and a polling-based async-signal-safe path, both serialized with explicit memory barriers; risk/study note: the async fallback busy-waits with `poll(..., 10)`, so it trades correctness and signal safety for latency/CPU efficiency.

## `sources/lttng-ust/src/lib/lttng-ust/futex.h`
Cross-platform futex abstraction header. It chooses between Linux `syscall(__NR_futex)`, FreeBSD `_umtx_op`, Cygwin async compat, or generic compat helpers, and documents the async vs noasync contract; study note: Linux explicitly falls back to async compat on `ENOSYS` because some kernels can surface that spuriously during restart paths.
