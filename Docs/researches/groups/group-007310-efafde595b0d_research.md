## `sources/lttng-tools/configure.ac`
Autotools entry point for the whole tree: it selects C99/C++11 toolchains, warning/optimization flags, pthread/libtool behavior, host/arch/OS feature gates, and emits `config.h`, substituted variables, and the long `AC_CONFIG_FILES` makefile list. Important outputs are the many `CONFIG_*`, `VERSION_*`, default timer/port/channel constants, `AM_CONDITIONAL`s for binaries/tests/extras/docs, and dependency probes for `popt`, `libxml2`, `liburcu`, optional `kmod`, `lttng-ust`, Java/Python tooling, coverage, and manpage generation. Integration-wise this is the build policy root; main risks are option coupling, manual duplication of defaults and command descriptions into preprocessor space, in-place `m4/libtool.m4` rewriting, and platform-specific auto-disables that can silently change what gets built.

## `sources/lttng-tools/extras/.checkpatch.conf`
Repository-local configuration for `checkpatch`, explicitly treating `extras/` as non-kernel code with `--no-tree` and suppressing `BRACES_SINGLE_STMT`. It encodes a style policy: single-statement blocks must still use braces. Study note: this only affects contributors running `checkpatch`; drift versus other linters is possible.

## `sources/lttng-tools/extras/Makefile.am`
Top-level Automake fragment for `extras`, declaring only `bindings` and `core-handler` subdirectories. Its role is purely build graph wiring behind the `extras` feature gate from `configure.ac`. Risk is minimal, but anything not listed here is invisible to recursive builds/dist.

## `sources/lttng-tools/extras/bindings/Makefile.am`
Single-purpose recursive make file that descends into `swig`. It exists to keep the Python binding subtree isolated under `extras`. No logic beyond directory composition.

## `sources/lttng-tools/extras/bindings/swig/Makefile.am`
Conditional recursion gate: enters `python/` only when `PYTHON_BINDING` is enabled by `configure.ac`. This ties the subtree directly to the `--enable-python-bindings` option. Risk: disabled-by-default bindings can bit-rot because this directory is skipped in normal builds.

## `sources/lttng-tools/extras/bindings/swig/python/Makefile.am`
Build recipe for the SWIG Python module: generates `lttng.i` from `lttng.i.in`, compiles `lttng_wrap.c`, installs `lttng.py` plus `_lttng.la`, and links against `liblttng-ctl`, `libsessiond-comm`, and `libcommon-gpl`. It also weakens warning policy for generated SWIG code and forces C++ link mode with a fake `dummy.cpp` because the module depends on `libstdc++`. Main risks are generated-code warning churn, dependency on `PYTHON_INCLUDE`, and fragile SWIG/version interactions.

## `sources/lttng-tools/extras/bindings/swig/python/lttng.i.in`
SWIG interface template exposing a Python API over `lttng/lttng.h`, with manual enum/struct mirrors, typemaps for list-returning APIs, Python helper wrappers, and Python-side `Handle` logic. Important symbols include renamed constants like `DOMAIN_KERNEL`, wrappers like `list_sessions()`/`enable_event()`, and `%extend`-based `__repr__` methods for `Domain`, `Event`, `Channel`, and `Session`. High-risk areas are ABI drift because enums/structs are duplicated “by hand”, Python 2/3 compatibility assumptions, use of static buffers in `__repr__`, and visible wrapper inconsistencies such as the `list_sessions` tuple/padding mismatch and Python helper typos (`paddinf`, `ctx.type` vs underlying `ctx` field expectations).

## `sources/lttng-tools/extras/bindings/swig/python/tests/example.py`
Example consumer of the Python binding, showing session creation, channel/event setup, start/stop, and cleanup in kernel tracing mode. It demonstrates the intended public binding surface: `Domain`, `Channel`, `Event`, `Handle`, `create`, `enable_channel`, `enable_event`, `start`, `stop`, and `destroy`. It is documentation-by-execution, but hardcodes kernel tracepoints and paths, so it is environment-dependent and not a robust portability test.

## `sources/lttng-tools/extras/bindings/swig/python/tests/run.sh`
Thin shell wrapper that runs `python tests.py`. Its only dependency is a working `python` on `PATH`, not specifically `python3`. Risk: interpreter ambiguity versus the project’s broader Python 3 preference.

## `sources/lttng-tools/extras/bindings/swig/python/tests/tests.py`
`unittest` suite covering kernel and UST session flows plus a few auxiliary APIs using temporary output directories. It exercises creation, channel/event toggling, `add_context`, `channel_set_default_attr`, daemon liveness, listing domains, and start/stop cycles; test gating depends on `os.geteuid()` for kernel tests. Risks are strong environment assumptions (running daemon, available kernel tracepoints/UST providers, permissions), use of sleeps for timing, and a likely API-field mismatch in `ctx.type` given the visible SWIG struct field is `ctx`.

## `sources/lttng-tools/extras/core-handler/Makefile.am`
Automake fragment for the coredump helper sample: builds a local `crash` binary and distributes three shell scripts plus `README.md`. It is integration glue for a demo/utility, not installed production code. Main study note is that the helper is script-heavy, not library-backed.

## `sources/lttng-tools/extras/core-handler/crash.c`
Minimal test program whose `main()` just raises `SIGSEGV`. Its purpose is to trigger coredump-handler flows. Risk is none beyond being intentionally crashy; it is a harness component.

## `sources/lttng-tools/extras/core-handler/handler.sh`
Core-pattern handler script: if a root-owned `lttng-sessiond` is running, it triggers `lttng snapshot record`, then saves the incoming core image from stdin to `/tmp/lttng/core/core.$pid`. Dependencies are `pgrep`, `mkdir`, `cat`, an external `LTTNG_BIN`, and Linux core-pattern argument conventions. Risks are root-only assumptions, fixed `/tmp` paths, no quoting on some expansions, silent snapshot failures, and potential large-file/stdin handling issues.

## `sources/lttng-tools/extras/core-handler/install.sh`
Installer script that backs up `/proc/sys/kernel/core_pattern` to `core_pattern.bkp` and replaces it with a pipe to `handler.sh` plus kernel `%` specifiers. It integrates the sample handler with Linux coredump routing. Risks are privileged global system mutation, no rollback automation, and reliance on `readlink -e`/current script location.

## `sources/lttng-tools/extras/core-handler/test.sh`
End-to-end demo script that creates a snapshot session, enables `sched_switch`, starts tracing, crashes the sample binary, then stops and destroys the session. It ties together `crash`, `handler.sh`, and the external `lttng` CLI via `LTTNG_BIN`. Risks are environmental: requires working sessiond/kernel tracing, writable `/tmp/lttng`, and enough privilege for kernel events and core handling.

## `sources/lttng-tools/extras/pre-commit.py`
Repository hook runner implementing staged-file checks for C comment style, `clang-format`, optional `clang-tidy`, `black`, and SPDX tags. Important functions are `clang_format()`, `clang_tidy()`, `cpp_comment_style()` using `clang.cindex`, `python_blacken()`, and `spdx_tags()` with `is_text_file()`; file lists come from `git diff --cached --diff-filter=d`. Integration role is contributor-side quality enforcement; risks include toolchain version pinning (`clang-format` major 16), dependence on `libclang` Python bindings, simplistic MIME/text detection, and hook-only checks that CI must mirror to avoid drift.

## `sources/lttng-tools/include/Makefile.am`
Header-install manifest plus rules to regenerate `version.i` and `version-git.i` on every build while only rewriting files when content changes. It defines the public header surface (`lttng/...`), internal non-installed headers, include install directories for action/condition/event-rule namespaces, and version metadata extraction from Git and `version/*` files. ABI-wise this file is important because it enumerates installed public headers; risks are shell-heavy generation logic, fallback behavior differences inside/outside Git trees, and sanitization rules that may alter free-form version text.

## `sources/lttng-tools/include/lttng/action/action-internal.hpp`
Internal action base type and vtable: `struct lttng_action` carries `urcu_ref`, type, callbacks for validate/serialize/equality/destroy/rate-policy/error-query/MI serialization, plus execution counters. It also defines packed wire header `lttng_action_comm` and internal helpers like `lttng_action_create_from_payload()` and execution counter updates. Integration role is the common runtime/serialization contract for all trigger actions; risks are callback discipline, reference-count correctness, and packed protocol compatibility.

## `sources/lttng-tools/include/lttng/action/action.h`
Public opaque action API exposing `enum lttng_action_type`, `enum lttng_action_status`, `lttng_action_get_type()`, and `lttng_action_destroy()`. This is the stable top-level handle for trigger actions used by higher-level action-specific headers. Study note: the public surface is intentionally small; subtype behavior lives elsewhere.

## `sources/lttng-tools/include/lttng/action/list-internal.hpp`
Internal helpers for action-list deserialization and MI serialization, plus C++ random-access wrapper adapters in `lttng::ctl`. Important symbols are `lttng_action_list_create_from_payload()`, mutable borrow by index, and the `action_list_view`/`const_action_list_view` types backed by `random_access_container_wrapper`. Risks are exception boundaries in the C++ wrapper and dependency on `lttng_action_list_get_count()` staying consistent with underlying storage.

## `sources/lttng-tools/include/lttng/action/list.h`
Public API for composite trigger actions: create a list, append actions, query count, and fetch actions by index. It defines ownership rules clearly: the list owns contained actions and returned borrowed pointers. Integration role is enabling nested action trees; key risk is recursive/self-cycle prevention being a caller-visible precondition rather than enforced here.

## `sources/lttng-tools/include/lttng/action/notify-internal.hpp`
Internal layout for the “notify” action: parent `lttng_action` plus a `lttng_rate_policy *policy`, and a payload constructor. It is the minimal action subtype, likely used when only notification delivery is needed. Risk is ordinary ownership/lifetime management of the copied policy.

## `sources/lttng-tools/include/lttng/action/notify.h`
Public API for the “notify” action: create it, set/get its rate policy, and rely on `lttng_action_destroy()` for cleanup. The header makes “every time” the default rate policy. Study note: this is one of the simplest action subtypes and a good reference for the action/policy pattern.

## `sources/lttng-tools/include/lttng/action/path-internal.hpp`
Internal serialization/copy helpers for `lttng_action_path`, which stores an index vector describing how to descend action lists to reach a target action. Key functions are copy, payload create, and serialize. This is binary-protocol relevant because action paths are transmitted as serialized index arrays.

## `sources/lttng-tools/include/lttng/action/path.h`
Public opaque API for action paths with create/get-count/get-index/destroy functions and `lttng_action_path_status`. Its documentation explains the path semantics relative to nested action lists very explicitly. Integration role is addressing specific actions inside composite triggers; risk is index validity only being checked when paths are resolved elsewhere.

## `sources/lttng-tools/include/lttng/action/rate-policy-internal.hpp`
Internal contract for rate-policy serialization, equality, copy, execution checks, and MI serialization. It bridges public policy objects to payload transport and runtime execution control via `lttng_rate_policy_should_execute()`. Binary compatibility matters here because policy types are serialized/deserialized across components.

## `sources/lttng-tools/include/lttng/action/rate-policy.h`
Public API for rate-limiting trigger actions, with opaque `lttng_rate_policy`, status/type enums, constructors for `EVERY_N` and `ONCE_AFTER_N`, accessors, and destroy. This header defines the policy vocabulary consumed by multiple action subtypes. Study note: the API is value-oriented and copy-based; callers do not manipulate internal counters directly.

## `sources/lttng-tools/include/lttng/action/rotate-session-internal.hpp`
Internal constructor declaration for deserializing a “rotate session” action from a payload. Its presence shows rotation actions participate in the same generic action factory as other action types. Very small header; main relevance is wire-format integration.

## `sources/lttng-tools/include/lttng/action/rotate-session.h`
Public API for “rotate recording session” actions: create, set/get target session name, and set/get rate policy. The header documents that creation yields an initially invalid object until a session name is set. Risk area is caller ordering: validation depends on required fields being supplied before use.

## `sources/lttng-tools/include/lttng/action/snapshot-session-internal.hpp`
Internal payload-constructor declaration for “snapshot session” actions. It signals the existence of serialized snapshot-action transport without exposing representation. No extra logic beyond factory integration.

## `sources/lttng-tools/include/lttng/action/snapshot-session.h`
Public API for “take recording session snapshot” actions, including target session name, optional moved-in `lttng_snapshot_output`, and rate policy management. This subtype is richer than rotate/start/stop because it carries both session identity and output configuration. Risks are ownership transfer of `output` and the initially invalid state until required properties are set.

## `sources/lttng-tools/include/lttng/action/start-session-internal.hpp`
Internal deserialization entry point for “start session” actions. It plugs the subtype into generic action payload parsing. Minimal but ABI-relevant through protocol support.

## `sources/lttng-tools/include/lttng/action/start-session.h`
Public API for “start recording session” actions with create, set/get session name, and set/get rate policy. The pattern matches rotate/stop: initial invalid object, then caller populates required fields. Study note: this family of headers is intentionally regular, which helps compare subtype semantics quickly.

## `sources/lttng-tools/include/lttng/action/stop-session-internal.hpp`
Internal deserialization entry point for “stop session” actions. Like the other `*-internal.hpp` action subtype headers, it exists for generic payload reconstruction. No standalone logic beyond integration.

## `sources/lttng-tools/include/lttng/action/stop-session.h`
Public API for “stop recording session” actions with the usual create/session-name/rate-policy methods. It is structurally parallel to `start-session.h` and `rotate-session.h`. Risk is the same precondition-heavy workflow: invalid until configured.

## `sources/lttng-tools/include/lttng/channel-internal.hpp`
Internal representation and wire format for channels: `lttng_channel_extended` and packed `lttng_channel_comm` carry counters, timers, blocking timeout, allocation/preallocation policy, and optional watchdog/auto-reclaim fields. Important helpers create/copy/serialize channels and set default extended attributes. This header is ABI/binary-tooling significant because it defines packed communication layout and optional-field encoding.

## `sources/lttng-tools/include/lttng/channel.h`
Public channel API and data structures: `lttng_channel_attr`, `lttng_channel`, property enums/status codes, lifecycle functions, listing/enabling/disabling, and accessors for counters, timers, blocking timeout, allocation/preallocation policy, and auto-reclaim. It is a central public ABI surface for trace buffer configuration, with detailed documented validity rules for attributes like power-of-two buffer sizes. Risks/study notes: the struct is semi-public and padding-sensitive, many APIs depend on domain-specific preconditions, and some extended properties only make sense for UST/per-UID channels.

## `sources/lttng-tools/include/lttng/clear-handle.h`
Public opaque handle for asynchronous session-clearing operations, with wait/get-result/destroy functions and status enums. It models a two-step flow: initiate elsewhere, then block/poll and fetch final `lttng_error_code`. Integration role is async control-plane coordination; risk is misuse before completion because result retrieval explicitly depends on a prior successful wait.

## `sources/lttng-tools/include/lttng/clear.h`
Public API to initiate recording-session clearing via `lttng_clear_session()`, returning a `lttng_clear_handle`. The documentation spells out mode-specific semantics for local/network/snapshot/live sessions and names notable relay/consumer failure codes. Study note: clearing guarantees are semantic, not instantaneous, which is why the async handle exists.

## `sources/lttng-tools/include/lttng/condition/buffer-usage-internal.hpp`
Internal state and wire structs for “buffer usage high/low” conditions and their evaluations. `lttng_condition_buffer_usage` stores mutually exclusive byte/ratio thresholds, session/channel names, and optional domain, while packed comm structs serialize them; evaluation structs carry `buffer_use` and `buffer_capacity`. Risks are threshold-mode exclusivity, payload compatibility, and domain/name completeness being necessary for validation elsewhere.

## `sources/lttng-tools/include/lttng/condition/buffer-usage.h`
Public API for buffer-usage trigger conditions and evaluations: create low/high conditions, set/get thresholds by ratio or bytes, bind session/channel/domain, and query evaluation usage in bytes or ratio. It defines a fairly rich property model while keeping condition/evaluation objects opaque. Study note: the docs make clear that ratio and byte thresholds override each other, which is important when reading setter sequences.

## `sources/lttng-tools/include/lttng/condition/condition-internal.hpp`
Internal condition base type and vtable, mirroring the action framework: `lttng_condition` has type, refcount, validate/serialize/equality/destroy/MI callbacks, plus packed `lttng_condition_comm`. Core helpers manage refcounts, validation, generic payload creation/serialization, equality, and MI formatting. Integration role is foundational for every trigger condition subtype; risks are the usual callback/reference/payload versioning issues.

## `sources/lttng-tools/include/lttng/condition/condition.h`
Public opaque base API for trigger conditions with type/status enums, `lttng_condition_get_type()`, and destroy. The enum space includes session-consumed-size, buffer-usage high/low, session-rotation ongoing/completed, and event-rule matches. It is the top-level public entry point for all condition subtypes.

## `sources/lttng-tools/include/lttng/condition/evaluation-internal.hpp`
Internal base representation for condition evaluations, carrying the originating `lttng_condition_type` plus subtype serialize/destroy callbacks and a packed wire header. Generic helpers initialize, deserialize based on a condition, and serialize evaluations. Binary relevance is high because evaluations travel over payloads and are type-tagged by condition kind.

## `sources/lttng-tools/include/lttng/condition/evaluation.h`
Public opaque evaluation API with status enum, type query, and destroy. It is intentionally minimal because subtype-specific accessors live in specialized headers such as buffer-usage evaluation APIs. Study note: evaluation type mirrors condition type, not a separate enum family.

## `sources/lttng-tools/include/lttng/condition/event-rule-matches-internal.hpp`
Internal definition of the “event rule matches” condition and evaluation. Important symbols are `lttng_capture_descriptor` (event expression plus compiled bytecode), `lttng_condition_event_rule_matches` with optional error counter index and a dynamic array of capture descriptors, and `lttng_evaluation_event_rule_matches` which stores MessagePack capture payload plus a lazily decoded cached `lttng_event_field_value`. Integration role is advanced trigger matching/capture; main risks are bytecode generation correctness, cache/payload coherence, and ownership of dynamic arrays and decoded values.
