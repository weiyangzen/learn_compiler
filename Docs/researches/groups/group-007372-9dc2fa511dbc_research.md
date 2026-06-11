## `sources/lttng-ust/src/lib/Makefile.am`
Top-level Automake dispatcher for `src/lib`; it builds the core libraries first and conditionally adds plugin/agent subdirs behind `ENABLE_*` feature flags. It also installs `lttng-ust.pc` and `lttng-ust-ctl.pc`, so this file is the packaging/build entry point that controls which ABI surfaces exist in a given build.

## `sources/lttng-ust/src/lib/lttng-ust-common/Makefile.am`
Builds `liblttng-ust-common.la` from shared runtime pieces: clock/getcpu override support, fd tracking, UST-flavored URCU, and cancel-state helpers. Key dependencies are `src/common/libcommon.la` and `$(DL_LIBS)`; versioning is explicit via `$(LTTNG_UST_LIBRARY_VERSION)`, so this library is intended as a reusable internal/common ABI component.

## `sources/lttng-ust/src/lib/lttng-ust-common/clock.c`
Implements trace clock override plumbing around global `lttng_ust_trace_clock`, with default monotonic callbacks and opt-in plugin loading via `LTTNG_UST_CLOCK_PLUGIN`. Important symbols are the `*_set_*_cb`, `*_get_*_cb`, `lttng_ust_enable_trace_clock_override()`, and `lttng_ust_clock_init()` entry points; ordering relies on URCU/CMM barriers before publishing `user_tc`. Risks: override becomes immutable once published (`-EBUSY`), plugin init must export `lttng_ust_clock_plugin_init`, and default UUID reads `/proc/sys/kernel/random/boot_id`, making Linux `/proc` availability part of behavior.

## `sources/lttng-ust/src/lib/lttng-ust-common/clock.h`
Thin hidden-visibility declaration for `lttng_ust_clock_init()`, layered on top of `common/clock.h`. Its role is purely internal constructor-time integration for common library users.

## `sources/lttng-ust/src/lib/lttng-ust-common/fd-tracker.c`
Maintains a mutex-protected hash table of FDs owned by LTTng-UST and provides safe wrappers for `close`, `fclose`, `closefrom`, and `close_range` that refuse to close tracked descriptors. Important mechanics are TLS nest counter `ust_fd_mutex_nest`, `ust_safe_guard_fd_mutex`, `lttng_ust_fd_tracker_init()`, `lttng_ust_lock_fd_tracker()`, `lttng_ust_add_fd_to_tracker()`, and the range-splicing logic in `lttng_ust_safe_close_range_fd()`. Risks/study points: signal masking and cancel-state suppression are part of correctness, stdio FDs 0-2 are forcibly duplicated away, many invariants are enforced with `assert`, and fork reinitialization explicitly clears inherited table state.

## `sources/lttng-ust/src/lib/lttng-ust-common/fd-tracker.h`
Hidden declarations for tracker init and TLS pre-allocation. This header exists so constructors and wrappers can force TLS setup before taking nested locks.

## `sources/lttng-ust/src/lib/lttng-ust-common/getcpu.c`
Provides a replaceable `lttng_ust_get_cpu_sym` callback and loads an optional getcpu plugin from `LTTNG_UST_GETCPU_PLUGIN`. The ABI contract mirrors the clock plugin model: a shared object must export `lttng_ust_getcpu_plugin_init()` and call `lttng_ust_getcpu_override()` to publish a callback.

## `sources/lttng-ust/src/lib/lttng-ust-common/getcpu.h`
Hidden declaration for `lttng_ust_getcpu_plugin_init()`. Integration is constructor-driven and internal.

## `sources/lttng-ust/src/lib/lttng-ust-common/lttng-ust-urcu-pointer.c`
Exports wrapper symbols for pointer RCU operations to non-LGPL-compatible code while keeping the real implementation in static/internal URCU headers. Symbols like `lttng_ust_rcu_set_pointer_sym` and `lttng_ust_rcu_cmpxchg_pointer_sym` add write barriers before atomic ops, so this file is small but ABI-relevant.

## `sources/lttng-ust/src/lib/lttng-ust-common/lttng-ust-urcu.c`
Large userspace-RCU implementation specialized for LTTng-UST: thread registry, grace-period synchronization, membarrier acceleration, fork handling, and reader TLS lifecycle. Key state includes `lttng_ust_urcu_gp`, TLS `lttng_ust_urcu_reader`, registry arena/chunks, `rcu_gp_lock`, `rcu_registry_lock`, and APIs like `lttng_ust_urcu_synchronize_rcu()`, `*_register_thread()`, `*_before_fork()`, `*_after_fork_*()`. Risks/study notes: correctness depends on signal masking plus memory barriers, registry memory is intentionally non-relocatable after publication, destructor/refcount behavior is subtle, and Linux/non-Linux `mremap`/`membarrier` fallbacks materially change performance and failure behavior.

## `sources/lttng-ust/src/lib/lttng-ust-common/ust-cancelstate.c`
Implements per-thread nested cancellation suppression around critical sections. `lttng_ust_cancelstate_disable_push/pop()` preserve the outermost prior cancellation state; misuse or imbalance returns `-1` and logs errors.

## `sources/lttng-ust/src/lib/lttng-ust-common/ust-common.c`
Defines `lttng_ust_common_ctor()` as the shared initialization sequence for fd tracking, clock plugin setup, and getcpu plugin setup, plus `lttng_ust_common_alloc_tls()`. Its main role is constructor-order hardening: dependent libraries are expected to call it explicitly because cross-DSO constructor order is not reliable.

## `sources/lttng-ust/src/lib/lttng-ust-ctl.pc.in`
Pkg-config template for the public control library. Consumers linking against `lttng-ust-ctl` also get `-llttng-ust-common`; no additional `Requires:` are exported, so transitive ABI exposure is kept in `Libs:`.

## `sources/lttng-ust/src/lib/lttng-ust-ctl/Makefile.am`
Build recipe for `liblttng-ust-ctl.la`, linking together common code, ring buffer, counter, `ustcomm`, and `libcommon`. This library is the main control-plane/user-space consumer interface over the UST ABI.

## `sources/lttng-ust/src/lib/lttng-ust-ctl/ustctl.c`
Primary control library implementation: it speaks the UST socket ABI, manages object handles, creates sessions/channels/events/counters, wraps ring-buffer consumer operations, and exposes registration/notification helpers. Important clusters are socket command helpers (`ustcomm_send_*` / `recv_*` usage), SIGBUS transaction handling for mmapped buffers, consumer structs (`lttng_ust_ctl_consumer_channel/stream/packet`), stalled-subbuffer repair, iterator APIs, and counter/channel/stream object marshaling. Risks/study notes: this file is ABI-dense and concurrency-sensitive, many paths rely on exact reply/socket synchronization, SIGBUS protection is essential around mapped shared memory, object duplication/release must preserve FD ownership carefully, and there is at least one suspicious field use in `lttng_ust_ctl_send_counter_cpu_data_to_ust()` where `counter_channel.shm_fd` is read from a counter-CPU object.

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/Makefile.am`
Builds two instrumentation helper DSOs, `liblttng-ust-cyg-profile` and `-fast`, both linked against `liblttng-ust`. The distinction is source-level and reflected in separate test/run scripts, implying two tracing granularity/perf tradeoffs.

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile-fast.c`
Implements GCC `-finstrument-functions` hooks `__cyg_profile_func_enter/exit` and emits tracepoints with only the instrumented function address. The `no_instrument_function` attribute prevents recursion; integration depends entirely on the tracepoint provider declared in the paired header.

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile-fast.h`
Tracepoint provider definition for the “fast” cyg-profile variant. It exposes `func_entry` with stored address and `func_exit` with an unused argument field, using hidden provider definitions and `tracepoint-event.h` codegen conventions.

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile.c`
Same instrumentation-hook pattern as the fast variant, but records both `this_fn` and `call_site`. This is richer but likely costlier; correctness still depends on avoiding self-instrumentation.

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile.h`
Tracepoint provider definition for full cyg-profile instrumentation. It uses an event class `func_class` shared by `func_entry`/`func_exit`, capturing function and call-site addresses as hex fields.

## `sources/lttng-ust/src/lib/lttng-ust-dl/Makefile.am`
Builds the `liblttng-ust-dl` interposition library from the wrapper and tracepoint provider files, linking against `liblttng-ust`, `libcommon`, and `dl`. `UST_COMPONENT=liblttng-ust-dl` suggests logging/component tagging in shared common code.

## `sources/lttng-ust/src/lib/lttng-ust-dl/lttng-ust-dl.c`
Interposes `dlopen`, `dlmopen` (optional), and `dlclose`, forwards to libc via `RTLD_NEXT`, then emits tracepoints describing loaded/unloaded DSOs and their ELF metadata. Important helpers are `_lttng_ust_dl_libc_*`, `lttng_ust_dl_dlopen/dlmopen`, and the call to `lttng_ust_dl_update(LTTNG_UST_CALLER_IP())` after each operation. Risks: runtime depends on `realpath`, `dlinfo`, and ELF helpers succeeding; interposition correctness is sensitive to recursion and late symbol resolution.

## `sources/lttng-ust/src/lib/lttng-ust-dl/ust_dl.c`
Minimal tracepoint probe instantiation unit for the dl provider. Its only real job is triggering code generation from `ust_dl.h`.

## `sources/lttng-ust/src/lib/lttng-ust-dl/ust_dl.h`
Tracepoint schema for DSO lifecycle events: `dlopen`, optional `dlmopen`, `build_id`, `debug_link`, and `dlclose`. Payloads are ABI-relevant because they encode base address, path, flags, ELF memory size, build-id bytes, and debug-link metadata.

## `sources/lttng-ust/src/lib/lttng-ust-fd/Makefile.am`
Builds `liblttng-ust-fd.la`, the libc close/fclose/close_range interposition layer, linked against both `liblttng-ust` and `liblttng-ust-common`. This separation makes fd protection optional/deployable as its own preloadable library.

## `sources/lttng-ust/src/lib/lttng-ust-fd/lttng-ust-fd.c`
Installs wrappers for `close`, `fclose`, `close_range`, and platform `closefrom`, resolving original libc symbols in the constructor to preserve async-signal-safety of the overrides. Integration is direct with the common fd tracker via `lttng_ust_safe_*`; the main risk is the pre-constructor window where a first call may still force symbol init, plus graceful degradation to `ENOSYS` when libc symbols are unavailable.

## `sources/lttng-ust/src/lib/lttng-ust-fork/Makefile.am`
Builds `liblttng-ust-fork.la`, the process-control interposition layer, with `UST_COMPONENT=liblttng-ust-fork`. This DSO exists to keep tracer state coherent across fork/clone/credential-namespace transitions.

## `sources/lttng-ust/src/lib/lttng-ust-fork/ustfork.c`
Wraps `fork`, `daemon`, Linux `clone/setns/unshare/setres*`, FreeBSD `rfork`, and various uid/gid setters, forwarding to libc but surrounding state-changing calls with `lttng_ust_before_fork/after_*` hooks. Important design points are lazy multi-thread-safe `dlsym` initialization, `LAZY_INITIALIZE_OR_NOSYS`, and the special `clone_fn` child trampoline for non-`CLONE_VM` clones. Risks: behavior is OS-conditional, some missing libc symbols only log and degrade, and correctness depends on those external `lttng_ust_after_*` hooks staying aligned with every wrapped syscall family.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/Makefile.am`
Simple Java-agent umbrella that delegates to `java` and `jni` subtrees. This file just wires the two halves of the Java agent build together.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/Makefile.am`
Selects Java agent jars by feature flags: always builds common/all, and conditionally JUL/Log4j/Log4j2 variants. It is the build-time switchboard for logging-framework-specific agent surfaces.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-all/Makefile.am`
Packages a compatibility umbrella jar `lttng-ust-agent-all-1.0.0.jar` plus symlinks including legacy `liblttng-ust-agent.jar`. There are no Java sources here; this is install/layout logic for downstream consumers expecting historical filenames.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/Makefile.am`
Builds the shared Java agent common jar and optionally generates the JNI header for `LttngContextApi` using either `javac -h` or `javah`. The source list shows the common agent is responsible for protocol parsing, context handling, filters, sessions, and utilities; JNI output lands in `../../jni/common`, so this Makefile is the Java/native bridge boundary.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/AbstractLttngAgent.java`
Base agent implementation coordinating registered handlers, enabled event-pattern refcounts, enabled app contexts, and two sessiond TCP client threads (root/user). Key symbols are `enabledPatterns`, `enabledEventNamesCache`, `enabledAppContexts`, `registerHandler()/unregisterHandler()`, `eventEnabled()/eventDisabled()`, and lazy `init()/dispose()`. Risks/study points: locking is mixed (`synchronized`, `ConcurrentHashMap`, `ReentrantLock`), cache invalidation is manual, and thread lifecycle is tied to handler count rather than explicit process lifetime.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/EventNamePattern.java`
Encapsulates an original sessiond event name and its compiled regex-like matcher, where bare `*` is wildcard and `\*` / `\\` are literal escapes. Equality/hash are intentionally based only on the original string, not `Pattern`, which is important for refcount map behavior.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/ILttngAgent.java`
Defines the Java agent contract plus `Domain` enum values used on the wire (`JUL=3`, `LOG4J=4`, `LOG4J2=6`). It exposes only domain lookup, handler registration, event-enabled query, and enabled app-context inspection, so most mutating sessiond-driven behavior lives in listener interfaces instead.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/ILttngHandler.java`
Minimal abstraction for logging handlers/appender objects managed by the agent. Only `getEventCount()` and `close()` are required, keeping framework-specific implementations thin.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/LTTngAgent.java`
Deprecated singleton convenience wrapper that auto-attaches JUL and Log4j handlers using reflection, without compile-time dependency on log4j classes. Integration role is backward compatibility; risks are mostly reflection-heavy failure handling, silent feature disablement, and broad `IllegalStateException` escalation if post-detection reflective attach/detach unexpectedly fails.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/ILttngTcpClientListener.java`
Callback contract implemented by agents to react to sessiond commands. It covers enable/disable event rules, enable/disable app contexts, and listing available events; this is the protocol-to-agent dispatch seam.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/LttngAgentResponse.java`
Base response type for agent-to-sessiond replies, serialized as a big-endian 32-bit return code. Important details are the built-in success/failure singletons and `ReturnCode` enum values; wire format is intentionally tiny and fixed-size.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/LttngTcpSessiondClient.java`
Implements the Java agent’s TCP control loop: discover port files, connect to root/user sessiond, register `(domain,pid,protocol version)`, then read command headers/payloads and dispatch to `SessiondCommand` handlers. Key dependencies are `CountDownLatch` for registration readiness, port-file conventions (`/var/run/lttng/agent.port`, `~/.lttng/agent.port`, `LTTNG_UST_APP_PATH`), and big-endian socket framing. Risks: reconnect is open-ended, command handling assumes payload sizes fit Java arrays, and protocol compatibility is pinned to major/minor `2.0`.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondCommand.java`
Abstract base for sessiond commands with the protocol command enum and helper `readNextString()`. This class is effectively the shared parser vocabulary for the Java-side agent protocol.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondCommandHeader.java`
Parses the fixed 16-byte command header: payload size, command type, and an unused command version, all big-endian. A notable study point is `CommandType.values()[buf.getInt() - 1]`, which assumes command codes remain dense and 1-based.

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondDisableAppContextCommand.java`
Concrete parser/executor for “disable application context” commands. It decodes two protocol strings, validates them, calls `agent.appContextDisabled(...)`, and maps unknown-context failures onto the same return code used for unknown logger names.
