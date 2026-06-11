## `sources/lttng-tools/src/common/ust-consumer/ust-consumer.cpp`
- Purpose: main UST consumer-side implementation for channel/stream lifecycle, sessiond command handling, metadata transport, snapshots, memory-usage reporting, memory reclamation, and stall recovery.
- Important symbols: `lttng_ustconsumer_recv_cmd()` is the central command dispatcher; `ask_channel()`, `create_ust_channel()`, `create_ust_streams()`, `send_channel_to_sessiond_and_relayd()`, and `send_streams_to_thread()` implement channel setup and publication; `lttng_ustconsumer_recv_metadata()` and `lttng_ustconsumer_request_metadata()` manage metadata cache ingestion; `snapshot_channel()`/`snapshot_metadata()` implement snapshot output; `lttng_ustconsumer_reclaim_stream_memory()` and `lttng_ustconsumer_try_reclaim_current_subbuffer()` implement sub-buffer reclamation; `lttng_ustconsumer_fixup_stalled_channel()` and `lttng_ustconsumer_quiescent_stalled_channel()` handle owner-id-based stall repair.
- Dependencies: heavily coupled to `lttng-ust-ctl` ABI (`lttng_ust_ctl_*`), consumer core objects (`lttng_consumer_channel`, `lttng_consumer_stream`, timers, relayd, metadata cache), URCU hash/list iteration, POSIX fd/syscall APIs, and sessiond wire structs from `sessiond-comm`.
- Integration role: this is the UST-specific backend plugged into the generic consumer daemon. It bridges sessiond control messages to tracer control objects, moves streams between local channel lists and worker-thread pipes, and emits protocol replies/payloads expected by sessiond.
- Risks: correctness depends on strict lock/RCU ordering and ownership transfer rules (`send_node`, `globally_visible`, timer locks); many error paths must coordinate fd cleanup, shm unlink/rmdir, and timer stop logic; memory reclamation and stall-fixup rely on nuanced tracer-side semantics (`timestamp_end`, consumed/produced positions, iterator ownership) and are race-prone by design; protocol handlers mix “status-only” and custom payload replies, so caller expectations must stay aligned with sessiond.
- Study notes: trace the major flows separately: `ASK_CHANNEL`/`GET_CHANNEL`, metadata push/setup, snapshot, reclaim-memory, and stall watchdog. Pay attention to the monitored vs non-monitored split, metadata vs data stream ops, and Linux-only `mincore()` memory accounting fallback to `fstat()`.

## `sources/lttng-tools/src/common/ust-consumer/ust-consumer.hpp`
- Purpose: public UST-consumer interface exposing command handling, metadata operations, stream/channel teardown, snapshot helpers, memory reclamation, and stall-recovery hooks.
- Important symbols/configuration: whole API is gated by `HAVE_LIBLTTNG_UST_CTL`; the enabled branch declares real entry points, while the disabled branch provides `-ENOSYS`/no-op stubs, with `lttng_ustconsumer_reclaim_stream_memory()` aborting if called without UST support.
- Dependencies: pulls in consumer core types, reclaim result types, exception support, `std::set`, and chrono/optional types through included headers.
- Integration role: header contract between generic consumer code and the UST-specific implementation; also defines the feature-disabled ABI surface so callers can compile unconditionally.
- Risks: the stub branch must match the enabled signatures exactly; one visible inconsistency is the disabled `lttng_ustconsumer_recv_metadata()` stub lacking the `wait` parameter present in the real declaration, which is an ABI/API drift risk if compiled in this mode.
- Study notes: use this file to identify the externally consumed surface of `ust-consumer.cpp`; the most important runtime extension points are `recv_cmd`, `request_metadata`, `reclaim_stream_memory`, and `try_reclaim_current_subbuffer`.

## `sources/lttng-tools/src/common/utils.cpp`
- Purpose: shared low-level utility implementation for fd/pipe helpers, directory and pid-file creation, parsing, environment/path lookup, memory-info probing, CPU mask parsing, formatting, and miscellaneous process utilities.
- Important symbols: `utils_create_pipe*_...`, `utils_close_pipe()`, `utils_stream_file_path()`, `utils_parse_size_suffix()`, `utils_parse_time_suffix()`, `utils_get_rundir()`, `utils_get_cpu_count()`, `utils_check_enough_available_memory()`, `list_open_fds()`, and human-readable formatters like `utils_string_from_size()` / `utils_string_from_period()`.
- Dependencies: POSIX I/O/syscalls, passwd/group database APIs, `/proc` parsing on Linux, `lttng_directory_handle`, secure env wrappers, dynamic buffer helpers, exception helpers, and small C++ wrappers like `input_stream_descriptor`.
- Integration role: common substrate reused across tracing daemons and libraries; in the provided subset, `utils_create_pipe_cloexec_nonblock()` is directly used by UST metadata stream setup.
- Risks: several helpers are Linux- or `/proc`-dependent; some functions intentionally return coarse fallback results (`MemTotal` when `MemAvailable` missing); `utils_create_pipe_cloexec_nonblock()` overwrites file status flags with `O_NONBLOCK` instead of OR-ing, which is acceptable for fresh pipe fds but worth remembering; `utils_get_home_dir()` uses `getpwuid()` and returns process-global data.
- Study notes: split this file mentally into clusters: fd/path helpers, parsers, OS/account lookup, CPU/memory discovery, and formatting. The newer C++-style code paths (`fmt`, exceptions, RAII wrappers) coexist with older C-style helpers.

## `sources/lttng-tools/src/common/utils.hpp`
- Purpose: declarations for shared utility helpers plus a small header-only helper to atomically create/update “value files”.
- Important symbols/configuration: constants `KIBI_LOG2`/`MEBI_LOG2`/`GIBI_LOG2`; prototypes mirror `utils.cpp`; template `utils_create_value_file()` writes to `filepath.tmp` then renames into place, giving an atomic update pattern.
- Dependencies: common error/exception/string-view headers, `lttng-error.h`, and C++ stream/string/vector types.
- Integration role: central utility API consumed across the project; exposes both legacy C-style helpers and newer throwing C++ helpers.
- Risks: `utils_create_value_file()` uses `rename()` for atomic replacement but does not fsync the temp file or parent directory, so durability is weaker than strict crash-safe update semantics.
- Study notes: this header is useful for spotting which helpers are intended to be reused broadly; compare declarations against `utils.cpp` when auditing feature coverage and exception behavior.

## `sources/lttng-tools/src/common/uuid.cpp`
- Purpose: UUID conversion, parsing, nil-checking, and RFC4122 version-4 generation.
- Important symbols: `lttng_uuid_to_str()`, `lttng::utils::uuid_to_str()`, `lttng_uuid_from_str()`, `lttng_uuid_is_nil()`, and `lttng_uuid_generate()`.
- Dependencies: string helpers, error/logging, formatting, and `lttng::random::produce_best_effort_random_seed()` for one-time seeding.
- Integration role: shared UUID utility for converting between binary `lttng_uuid` and text forms and for generating identifiers used elsewhere in the project.
- Risks: generation uses `rand()`/`srand()` after a one-time seed, which is weaker and more stateful than a dedicated CSPRNG; initialization flag `lttng_uuid_is_init` is not synchronized, so concurrent first use is a thread-safety concern.
- Study notes: the version/variant bits are explicitly patched after random byte generation. Parsing validates exact string length before `sscanf`.

## `sources/lttng-tools/src/common/uuid.hpp`
- Purpose: UUID type definition, string-format macros, and public declarations.
- Important symbols/configuration: `lttng_uuid` as `std::array<uint8_t, 16>`, length/version constants, `LTTNG_UUID_FMT`, `LTTNG_UUID_FMT_VALUES`, and `LTTNG_UUID_SCAN_VALUES`.
- Dependencies: only standard integer/string/array support plus local macros.
- Integration role: shared ABI-friendly UUID contract used by C and C++ code.
- Risks: macro-based scanf/printf formatting is convenient but fragile if reused incorrectly; `lttng_uuid_is_equal()` is declared here but not implemented in the provided subset, so its definition lives elsewhere.
- Study notes: this header is the authoritative binary/text layout reference for UUID handling in the repo subset.

## `sources/lttng-tools/src/common/version-git.cpp`
- Purpose: trivial accessor returning the build-generated Git version string.
- Important symbols/configuration: `lttng::get_git_version() noexcept` returns `GIT_VERSION` from generated include `version-git.i`.
- Dependencies: generated build artifact `version-git.i` and corresponding declaration header.
- Integration role: isolates build-time version stamping behind a stable function.
- Risks: behavior depends entirely on generated include contents; if generation fails or lags, runtime version reporting will be wrong even though this source is simple.
- Study notes: useful as a marker that Git version injection is handled at build time, not computed dynamically.

## `sources/lttng-tools/src/common/waiter.cpp`
- Purpose: waiter/waker synchronization primitive built on URCU wait-free stacks, futexes, and atomics.
- Important symbols: `lttng::synchro::waiter::arm()`, `wait()`, `get_waker()`, `waker::wake()`, and `wait_queue::wake_all()`. Internal state flags are `WAITER_WAITING`, `WAITER_WOKEN_UP`, `WAITER_RUNNING`, `WAITER_TEARDOWN`.
- Dependencies: URCU futex/uatomic/wfstack APIs, `poll()` for teardown wait backoff, and local logging/assert macros.
- Integration role: provides a reusable blocking wakeup mechanism where waiter memory is owned by the waiting side and wakers must coordinate teardown safely.
- Risks: semantics are subtle: `wake()` assumes the state is exactly `WAITER_WAITING` on entry, and the two-phase wake/teardown protocol must be followed to avoid use-after-free; correctness depends on memory barriers and futex semantics.
- Study notes: read the comments around ownership and teardown carefully. The design busy-spins briefly before futex sleep, then busy-spins briefly before `poll()`-based teardown wait.

## `sources/lttng-tools/src/common/waiter.hpp`
- Purpose: class declarations for the waiter/waker/wait_queue synchronization abstraction.
- Important symbols/configuration: `waker` wraps a reference to the waiter state; `waiter` embeds a `cds_wfs_node` and non-copyable state word; `wait_queue` owns a URCU wait-free stack and offers `add()`/`wake_all()`.
- Dependencies: URCU wfstack and local macros; exposed as C++ classes under `lttng::synchro`.
- Integration role: public interface for the synchronization implementation in `waiter.cpp`.
- Risks: the API does not enforce correct lifetime/arming usage at type level; callers must honor the documented pattern of arming before sharing and keeping waiter storage alive until teardown completes.
- Study notes: header comments explicitly say this is adapted from userspace-rcu `urcu-wait.h`, which helps frame its concurrency model.

## `sources/lttng-tools/src/lib/Makefile.am`
- Purpose: top-level Automake dispatch for library subdirectories.
- Important symbols/configuration: conditional `SUBDIRS += lttng-ctl` under `BUILD_LIB_LTTNG_CTL`; conditional `SUBDIRS += tpp` under `HAVE_LIBLTTNG_UST_CTL`.
- Dependencies: Autotools conditionals defined by configure-time feature detection.
- Integration role: controls which libraries are built in this subtree based on feature configuration.
- Risks: build graph changes with configure flags, so downstream packaging or ABI expectations must account for optional omission of `lttng-ctl` or `tpp`.
- Study notes: this file is minimal but shows that UST control support gates an additional `tpp` library build.

## `sources/lttng-tools/src/lib/lttng-ctl/Makefile.am`
- Purpose: Automake recipe for building and installing `liblttng-ctl`.
- Important symbols/configuration: `liblttng_ctl_la_SOURCES` enumerates translation units; `liblttng_ctl_la_LDFLAGS` exports symbols via `liblttng-ctl.sym` and enforces linker version script `liblttng-ctl.map`; `liblttng_ctl_la_LIBADD` links against `libsessiond-comm.la` and `libcommon-lgpl.la`; installs `lttng-ctl.pc`.
- Dependencies: project-wide `aminclude_static.am`, local symbol/version-script files, and common/sessiond communication libraries.
- Integration role: defines the public control library build, packaging, and symbol-visibility policy.
- Risks: symbol export control is split between `.sym` and `.map`, so drift between source and export lists can break ABI promises; `LT_NO_UNDEFINED` means missing symbols fail the link.
- Study notes: the `EXTRA_DIST` ABI reference artifacts indicate ABI tracking is part of the library maintenance process.

## `sources/lttng-tools/src/lib/lttng-ctl/REUSE.toml`
- Purpose: SPDX/REUSE metadata for licensing one ABI reference artifact.
- Important symbols/configuration: declares `version = 1`; annotates `abi_ref/0.0.0/x86_64-64bit-linux/abi.xml` with `SPDX-FileCopyrightText = "2026 EfficiOS Inc."` and `SPDX-License-Identifier = "CC0-1.0"`.
- Dependencies: REUSE tooling conventions rather than runtime code.
- Integration role: keeps licensing metadata for generated/distributed ABI reference data separate from code licensing.
- Risks: narrow path annotation means new ABI reference files would need explicit updates to stay compliant.
- Study notes: relevant for build/release compliance, not runtime behavior.
