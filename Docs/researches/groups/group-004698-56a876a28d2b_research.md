## `sources/bpftrace/src/types.cpp`
Implements bpftrace’s concrete type behavior: stringification (`typestr`, stream operators), compatibility/equality/order for `SizedType`, factory helpers (`CreateInt*`, `CreatePointer`, `CreateStack`, etc.), builtin-name lookup, array normalization, and type promotion for integers, tuples, records, pointers, and map-aggregate pseudo-types. It depends on `Struct` layout metadata, `AsyncEvent` buffer/cgroup/timestamp structs for ABI-sized types, and `FatalUserException` for bounds failures. Integration-wise, this is the core semantic type engine used by parsing, type checking, map metadata, and output formatting. Risks: compatibility and ordering are intentionally different in places (records compare by position for ordering but by field-name lookup for compatibility), `CreateBuffer()` size includes metadata headroom, and pointer promotion rebuilds address space from the new pointee path, so subtle ABI or inference bugs here propagate widely. Study the promotion rules and `normalize_array_to_sized_type()` first; they encode several non-obvious language semantics.

## `sources/bpftrace/src/types.h`
Declares the type system surface: `Type`, `AddrSpace`, `StackMode`, `StackType`, `TimestampMode`, `SizedType`, factory functions, builtin-type lookup, type promotion helpers, and stream/string conversion. `SizedType` stores byte/bit width, pointee/element type, C/tuple/record structure links, signedness, sign-flexibility, address space, BTF pointer tags, context-access state, and array arity. Dependencies include `bpf/bpf.h` for `bpf_stack_build_id`, cereal serialization, config parsing, and LLVM-style `Result`. This header is the central contract shared across AST typing, map schema, BTF/C parser integration, and output code. Risks: many invariants are enforced only by `assert()`, `GetPointeeTy()` mutates propagated address-space semantics on return, and serialization omits some newer fields (`num_elements_`, `btf_type_tags_`, `sign_flexible_`, `ts_mode` are not archived here as shown), which is worth auditing if persisted state matters.

## `sources/bpftrace/src/types_format.cpp`
Formats runtime `OpaqueValue` blobs into printable/output-plugin values based on `SizedType`, and formats whole BPF maps including histograms, linear histograms, time series, per-CPU reductions, records, tuples, strings, stacks, symbols, timestamps, and aggregate map values. It depends heavily on `BPFtrace` runtime helpers (`resolve_*`, `get_stack`, config), `ast::CDefinitions`/BTF enum definitions, `RequiredResources` map metadata, and utility reducers in `util/stats.h`. Integration role: this is the bridge from raw kernel/user memory layouts into frontend-visible output objects. Risks: formatting assumes precise ABI layouts for stack/build-id/buffer/timestamp/cgroup event payloads; string truncation uses a heuristic that may append the truncation trailer for exact-fit strings; sorting is only implemented for integer/string keys; record bitfield extraction only supports 8/16/32/64-bit integer bitfields.

## `sources/bpftrace/src/types_format.h`
Declares formatting entry points for single values and whole maps plus `TypeFormatError`, and exposes `sort_by_key()` mainly for tests. Dependencies are `BPFtrace`, output model types, `SizedType`, `OpaqueValue`, and `Result`. It integrates the type system with output backends. Main study note: the split between `Result<output::Primitive>` and `Result<output::Value>` reflects scalar-vs-aggregate formatting responsibilities.

## `sources/bpftrace/src/usyms.cpp`
Implements user-space symbol caching and resolution via either BCC or Blazesym, including pre-caching modes (`per_program`, `per_pid`, `none`), string formatting for perf/non-perf output, inline frame handling, and lifecycle cleanup of symbolizer/symcache state. It depends on `Config`, BCC/Blazesym C APIs, process enumeration helpers, ELF symbol table loading, and scope guards. Integration-wise, this backs `usym`/user-stack resolution during formatted output and probe handling. Risks: behavior differs materially between BCC and Blazesym backends; per-program caching only makes sense without ASLR for executable-only fallback; BCC demangling ownership is worked around with a hack that assumes BCC internals remain stable.

## `sources/bpftrace/src/usyms.h`
Declares the `Usyms` service abstraction, exposing `cache()` and `resolve()` and storing backend-specific caches keyed by executable or pid. It depends on BCC headers, optional Blazesym, and `elf_symbol` metadata. This header defines the runtime symbol-resolution subsystem boundary. Study note: the API returns `std::vector<std::string>` because Blazesym can emit inlined-frame expansions, unlike BCC’s single string.

## `sources/bpftrace/src/util/CMakeLists.txt`
Build definition for the `util` static library. It enumerates utility sources, publishes `KERNEL_HEADERS_DIR` as a compile definition, and links `debugfs`, `libelf`, and zlib. Integration role: this is the build aggregation point for low-level helpers reused across `libbpftrace`. Risk is mostly build/config related: any source omitted here silently disappears from the library, and `KERNEL_HEADERS_DIR` becomes part of the ABI/config surface.

## `sources/bpftrace/src/util/bpf_funcs.cpp`
Materializes an array of BPF helper names from libbpf’s `__BPF_FUNC_MAPPER` macro and implements stream output for `bpf_func_id`. Dependency is the kernel/libbpf helper enum/macro contract. It integrates debugging/logging with symbolic helper names. Risk: array indexing assumes enum values map directly to generated table order.

## `sources/bpftrace/src/util/bpf_funcs.h`
Minimal declaration of `operator<<` for `bpf_func_id`, depending on `<bpf/bpf.h>`. It exists to make helper IDs printable across the codebase. Study note: no namespace wrapper here, so the operator is global.

## `sources/bpftrace/src/util/bpf_names.cpp`
Implements BPF program-name sanitization for verifier/kernel symbol constraints: invalid identifier characters become `_`, and names over legacy `KSYM_NAME_LEN` are truncated with a hash suffix. It depends only on standard algorithms/formatting. Integration role: generates safe BPF function/section names for emitted object code. Risk: hash-based truncation preserves uniqueness probabilistically, not absolutely.

## `sources/bpftrace/src/util/bpf_names.h`
Declares name sanitization and inline helpers for probe function names, section names, and watchpoint-setup probe naming. This is lightweight codegen naming policy shared by probe compilation paths. Study note: section names are prefixed with `"s_"`, which is a convention other tooling likely depends on.

## `sources/bpftrace/src/util/cgroup.cpp`
Provides cgroup ID/path utilities: inode-based path lookup within hierarchies, root discovery from `/proc/mounts`, wildcard-filtered path listing across v1/v2 mounts, and `resolve_cgroupid()` using `name_to_handle_at` or a syscall fallback. It depends on filesystem traversal, wildcard helpers, and `FatalUserException`. Integration role: supports `cgroup_path_t` formatting and user-facing cgroup path resolution. Risks: recursive directory walks can be expensive, cache validity is inode/stat-based only, and the file-handle wrapper relies on layout assertions against libc/kernel headers for ABI correctness.

## `sources/bpftrace/src/util/cgroup.h`
Declares cgroup path/root/id helper APIs. Integration role is narrow but important for cgroup-aware builtins and output formatting. Study note: returned path lists are `(hierarchy-name, cgroup-path)` pairs, with v2 `"unified"` prioritized.

## `sources/bpftrace/src/util/cpus.cpp`
Reads online/possible CPU ranges from sysfs and computes a verifier-friendly max CPU mask by rounding possible CPU count up to the next power of two minus one. Depends on `util/math.h`. Integration role: supports per-CPU scratch/global variable indexing in generated BPF. Risk: assumes possible CPUs are dense from 0..N, matching Linux boot invariants.

## `sources/bpftrace/src/util/cpus.h`
Declares CPU topology helpers. It is a small interface layer for runtime and codegen users needing CPU counts/IDs. Study note: `get_max_cpu_id()` is not the literal max possible CPU ID; it is a verifier-oriented mask bound.

## `sources/bpftrace/src/util/env.cpp`
Parses environment variables into `uint64_t` or boolean values and forwards them through callbacks, throwing `FatalUserException` on invalid content. It depends on standard parsing and exception helpers. Integration role: late-bound config/env overrides. Risk: `get_uint64_env_var()` rejects parse failures but its message also claims zero is invalid even though the code only rejects failed extraction.

## `sources/bpftrace/src/util/env.h`
Declares env-var parsing helpers. It exposes a callback-based pattern instead of returning optional values. Study note: callers must expect exceptions rather than `Result` errors here.

## `sources/bpftrace/src/util/exceptions.h`
Defines two exception types: `EnospcException` and `FatalUserException`, both thin `std::runtime_error` wrappers. Integration role: escape hatches for fatal/user-facing control flow outside LLVM `Result` plumbing. Risk: mixed exception/`Result` error handling exists in this codebase; call chains need awareness.

## `sources/bpftrace/src/util/fd.h`
RAII wrapper for raw file descriptors with move-only ownership and implicit `int` conversion. It depends only on `close(2)` and `assert`. Integration role: simplifies pidfd/pipe/fd lifetime management in process utilities. Risk: `get()` asserts on invalid state, so moved-from misuse is fatal in debug builds.

## `sources/bpftrace/src/util/gfp_flags.cpp`
Formats Linux GFP allocation flag bitmasks into human-readable symbolic strings using an ordered compound-flag table plus hex fallback for unknown bits. Depends on the constants declared in `gfp_flags.h`. Integration role: user-facing formatting for kernel memory-allocation flags. Risk: correctness depends on keeping compound-flag order aligned with kernel `mmflags.h`.

## `sources/bpftrace/src/util/gfp_flags.h`
Defines kernel GFP bit positions, bit helpers, individual and compound flag constants, and the `GFPFlags` formatter API. It encodes a local mirror of Linux `gfp_types.h`. Integration role: allows decoding without depending on target kernel headers at runtime. Risk: this mirror can drift from newer kernels.

## `sources/bpftrace/src/util/hash.h`
Single generic `hash_combine()` helper copied from Boost-style combination logic. Integration role: utility for composite hash implementations elsewhere. Low risk and straightforward.

## `sources/bpftrace/src/util/int_parser.cpp`
Implements bpftrace-specific integer parsing with underscore separators, autodetected bases, scientific notation (`1e6`-style), typed suffixes (`u`, `ll`) and time-unit suffixes (`ms`, `s`, `h`), plus rich LLVM errors for overflow and format problems. Depends on `Result` and LLVM error logging. Integration role: parser/typechecker literal ingestion. Risks: scientific notation is deliberately limited to coefficient 1..9 and base-10 exponent semantics; suffix handling is table-driven and strict, so unsupported tails become hard errors.

## `sources/bpftrace/src/util/int_parser.h`
Declares `OverflowError`, `NumberFormatError`, and `to_uint`/`to_int`. It provides the literal-parsing contract used by parsing code. Study note: the API returns `Result`, not `optional`, because error messaging is part of user diagnostics.

## `sources/bpftrace/src/util/math.cpp`
Implements `round_up_to_next_power_of_two()` using the standard bit-hack. Integration role: CPU-mask and sizing calculations that need cheap power-of-two ceilings. Risk: intentionally limited to 32-bit inputs up to `2^31`.

## `sources/bpftrace/src/util/math.h`
Declares the power-of-two rounding helper. Narrow shared utility.

## `sources/bpftrace/src/util/memfd.cpp`
Implements `MemFd`, an RAII wrapper around `memfd_create` with full-read and full-write helpers returning `Result`. Depends on `SystemError` and POSIX fd/syscall APIs. Integration role: anonymous in-memory files for tool/library interop. Risks: `write_all()` performs a single `write()` and treats short writes as failure rather than retrying; `read_all()` relies on `fstat` size snapshots.

## `sources/bpftrace/src/util/memfd.h`
Declares the move-only `MemFd` abstraction and its `path()` view (`/dev/fd/<n>`). Integration role is lightweight fd/file plumbing. Study note: exposing the `/dev/fd` path is useful for subprocess/tool APIs that require filenames rather than fds.

## `sources/bpftrace/src/util/opaque.cpp`
Implements comparisons, ordering, hashing, and hex streaming for `OpaqueValue` byte blobs. Depends on `memcmp`-style raw-byte semantics. Integration role: lets raw map keys/values participate in maps, sorting, and debug output. Risk: ordering is lexical byte order, not typed semantic order.

## `sources/bpftrace/src/util/opaque.h`
Defines `OpaqueValue`, a type-erased owned-or-inline memory blob with allocation, copy-from-trivial/range helpers, slicing, typed `bitcast`, concatenation, and hashing. It depends on manual memory management and variant storage. Integration role: central raw-value carrier for maps, ring buffers, formatting, and tests. Risks: bounds failures throw `std::bad_alloc`, not a domain-specific error; small values are stored via `uintptr_t` inline bytes, so code relies on raw object representation; this class promises only first-order memory safety.

## `sources/bpftrace/src/util/paths.cpp`
Implements binary/path resolution: mount-namespace-aware executable lookup, wildcard expansion, ELF/shared-object validation, archive path detection, `$PATH`/near-self discovery, inode queries, canonicalization, pid-root path rebasing, and suffix-path matching. Depends on libelf, glob, filesystem, `/proc`, string utilities, and `Result`. Integration role: probe target resolution for uprobes/USDT and tool/runtime helper lookup. Risks: “unsafe mode” intentionally accepts any existing non-wildcard file, not just ELF; namespace comparison errors are silently ignored in some paths; wildcard expansion ignores per-entry errors.

## `sources/bpftrace/src/util/paths.h`
Declares the path/binary resolution API surface. This header forms the contract used by probe expansion, process launching, and runtime helpers. Study note: `resolve_binary_path()` returning multiple matches is intentional and consumed by higher-level ambiguity handling.

## `sources/bpftrace/src/util/proc.cpp`
Implements process abstractions over pidfds plus child-process spawning/control: `create_proc`, `create_child`, clone-based child bootstrap, exec/error handshake pipes, ptrace stop-at-exec mode, optional run-until-entry breakpointing on x86_64, wait/terminate/resume logic, and exit-status tracking. Depends on `FD`, `paths`, `strings`, ptrace/pidfd/clone syscalls, and `Result`. Integration role: supports features that need managed child processes, especially uprobe-related workflows. Risks: command parsing is a naive space split with no shell quoting semantics, `run_until_entry()` is x86_64-only and mutates process text with breakpoints, and several error paths rely on subtle parent/child pipe/ptrace sequencing.

## `sources/bpftrace/src/util/proc.h`
Declares abstract `Proc` and `ChildProc` interfaces plus factory functions. It defines the higher-level lifecycle contract for external processes. Study note: `wait()` returning `Result<bool>` distinguishes timeout from process exit cleanly.

## `sources/bpftrace/src/util/result.cpp`
Defines `SystemError` logging and a `std::ostream << llvm::Error` bridge using `raw_os_ostream`. Integration role: makes LLVM error-based APIs usable with normal streams/logging. Low risk but foundational to diagnostics.

## `sources/bpftrace/src/util/result.h`
Wraps LLVM `Expected`/`Error` as project-level `Result`, `OK`, `ErrorInfo`, `make_error`, `SystemError`, `handleErrors`, and `consumeError`. This is the dominant non-exception error-handling layer across the repository. Risk: the codebase mixes this with thrown exceptions; understanding which subsystems are exception-based vs `Result`-based matters during refactors.

## `sources/bpftrace/src/util/similar.h`
Inline heuristic for “similar enough” string matching via longest common substring against the shorter string’s half-length threshold. Integration role is likely typo suggestion/fuzzy matching. Risk: algorithm is intentionally simplistic and may have surprising false positives/negatives.

## `sources/bpftrace/src/util/stats.h`
Header-only reducers over `OpaqueValue` arrays for per-CPU sums, min/max-with-validity bits, and stats/average calculation. Integration role: used by map formatting and aggregate handling. Risk: these routines assume exact packed value layouts in map values, especially alternating `(value, set)` or `(total, count)` tuples.

## `sources/bpftrace/src/util/strings.cpp`
Implements string splitting/joining, prefix stripping, demangled-signature parameter removal, hex/ascii buffer formatting, lowercasing, truthy/falsy parsing, and whitespace normalization. Integration role: widely shared parsing/formatting glue. Risks: `erase_parameter_list()` is heuristic stack-based parsing, and `hex_format_buffer()` uses `sprintf` into a pre-sized buffer rather than safer stream formatting.

## `sources/bpftrace/src/util/strings.h`
Declares string utilities and inline trim helpers. This is a common low-level dependency across parsing, symbol handling, and process code. Study note: trims mutate in place and are not locale-aware.

## `sources/bpftrace/src/util/symbols.cpp`
Implements ELF symbol-table extraction via BCC, symbol/module string splitting for kernel symbol formats, addrrange parsing for kprobe blacklist-style lines, and a quick C++ mangling-prefix test. Integration role: supports symbol resolution, probe expansion, and blacklist/module parsing. Risk: text split helpers assume specific kernel/BCC string formats with assertions on malformed module suffixes.

## `sources/bpftrace/src/util/symbols.h`
Declares symbol lookup callbacks/structs, ELF symbol table extraction, mangling detection, and string split helpers. It defines the lightweight symbol metadata types used by user-symbol resolution and probe discovery. Study note: ELF symbol maps are sorted with `std::greater<>` specifically so `lower_bound` can resolve containing ranges.

## `sources/bpftrace/src/util/system.cpp`
Provides `/proc`/system helpers: resolve pid executable and maps, enumerate pids, execute subprocesses and capture output, collect mapped files for one/all running pids, read available memory, and enumerate thread IDs. Depends on filesystem, process control, and `Result`. Integration role: shared runtime introspection used by symbol caching, path resolution, and likely diagnostics. Risks: several caches are process-lifetime static and never invalidated; subprocess execution captures stdout/stderr together and treats any nonzero exit as `SystemError` without preserving command output in the error.

## `sources/bpftrace/src/util/system.h`
Declares process/system inspection helpers. It is a narrow utility interface for procfs-driven runtime discovery. Study note: `get_proc_maps` is overloaded for `pid_t` and string pid forms.

## `sources/bpftrace/src/util/temp.cpp`
Implements RAII temp-file/temp-dir creation and cleanup, with shared mutable-pattern handling for `mkostemp`/`mkdtemp`, full writes, and recursive directory deletion on destruction. Depends on `SystemError` and filesystem APIs. Integration role: scratch files/dirs for toolchain interop and tests. Risks: destructor cleanup is best-effort only, and fixed-name temp files use `O_EXCL` but not `O_CLOEXEC`.

## `sources/bpftrace/src/util/temp.h`
Declares move-only `TempFile` and `TempDir` wrappers and file creation within temp dirs. Integration role is temporary artifact lifecycle management. Study note: `TempDir::create_file()` does not create intermediate directories despite allowing path components in `name`.

## `sources/bpftrace/src/util/time.cpp`
Implements display-unit selection for nanosecond durations and stream formatting for units (`ns`, `ms`, `μs`, `s`). Integration role: human-readable duration formatting. Risk is minimal; note the microseconds symbol is Unicode.

## `sources/bpftrace/src/util/time.h`
Declares `DisplayUnit`, its stream formatter, and `duration_str()`. The enum values encode decimal precision width, not just labels, which is the key design detail.

## `sources/bpftrace/src/util/tseries.cpp`
Implements reduction of time-series bucket values across CPUs by epoch, supporting `none`, `avg`, `max`, `min`, and `sum` aggregation semantics, and returns the latest epoch plus reduced value as `OpaqueValue`. Depends on `SizedType`, `OpaqueValue`, and `TSeriesAggFunc`. Integration role: preprocessing for `tseries_t` map formatting. Risks: layout assumptions are strict (`val`, `meta`, `epoch` triplets), and “none” aggregation uses `meta` as recency/timestamp rather than a count.

## `sources/bpftrace/src/util/tseries.h`
Declares the time-series reduction helper. It is the bridge between raw map storage and formatter consumption. Study note: the reduced value remains opaque so the normal type formatter can reuse it.

## `sources/bpftrace/src/util/type_name.h`
Small template wrapper for passing string literals as template parameters and converting them back to runtime strings. Integration role: compile-time type naming where literal template args are otherwise awkward. Low risk and self-contained.

## `sources/bpftrace/src/util/wildcard.cpp`
Implements wildcard detection, tokenization on `*`, and ordered token matching with optional anchored start/end semantics. Depends on `split_string`. Integration role: probe/path/cgroup wildcard expansion. Risk: matching only understands `*` token sequences; character-class support is only detected by `has_wildcard()`, not implemented here.

## `sources/bpftrace/src/util/wildcard.h`
Declares wildcard helpers. It provides the small matching contract used by cgroup/path/probe discovery code.

## `sources/bpftrace/src/version.h.in`
CMake-configured header template defining build version and minimum supported kernel version constants. Integration role: compile-time version embedding and possibly startup compatibility checks. Risk is purely configuration drift if CMake substitutions are wrong.

## `sources/bpftrace/tests/CMakeLists.txt`
Build script for the main `bpftrace_test` binary and runtime/self/tools test assets. It wires dozens of unit tests, generated test data, sanitizer flags, GTest/GMock/Threads dependencies, and copies runtime fixtures into the build tree. Integration role: defines the repository’s primary C++ test harness composition. Study note: `-Werror=undef` is applied to tests, so test code must be preprocessor-clean.

## `sources/bpftrace/tests/ap_probe_expansion.cpp`
Unit tests for attach-point wildcard expansion and session merging across kprobe/kretprobe, uprobe/uprobe_multi, USDT, tracepoint, rawtracepoint, and BTF-backed fentry/rawtracepoint cases. Dependencies include the AST pass manager, mock `BPFtrace`/feature state, parser helpers, and AST matchers. Integration role: validates that probe expansion semantics preserve AST shape and feature-gated multi-attach behavior. Risks covered by the tests include wildcard no-match handling, `probe` builtin forcing full expansion, module syntax exceptions, and session collapsing of entry/return probes.

## `sources/bpftrace/tests/arch.cpp`
Parameterized architecture tests over supported machine types, checking register metadata, C definitions, return/program/stack pointer register mappings, and watchpoint mode validity. Depends on `arch/arch.h` and GTest typed tests. Integration role: guards per-architecture ABI metadata used for probe argument/register handling. Study note: failures here usually indicate broken target-specific register tables rather than generic logic.

## `sources/bpftrace/tests/ast.cpp`
Large generic AST cloning/comparison test suite. It generates variant instances for many AST node types, clones them through `clone()`, and verifies equality/ordering semantics across identical and distinct variants. Dependencies are core AST node classes, AST context/location, and GTest typed tests. Integration role: regression coverage for structural comparison and clone fidelity, which are prerequisites for pass correctness and AST matcher stability. Risk/study note: the test deliberately exercises both same-type/different-value and different-type comparisons, so it documents the repository’s total-ordering expectations for AST nodes.

## `sources/bpftrace/tests/ast_matchers.cpp`
Defines `PrintTo(const ASTContext&, std::ostream*)` via the AST `Printer` pass so GTest can render ASTs in matcher failures. Integration role: test-only diagnostics quality improvement. Low risk but useful when reading failing AST-structure tests.
