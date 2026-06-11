## `sources/lttng-tools/src/common/filter/filter-ast.hpp`
- Purpose: declares the filter parser’s AST model and parser context. `filter_node` represents root, expressions, binary ops, and unary ops; `filter_ast` owns the root and a GC list of allocated nodes.
- Important symbols/config: `node_type`, `op_type`, `unary_op_type`, `ast_link_type`, `ast_expt_type`; `filter_parser_ctx` carries scanner, AST, allocated strings, generated IR root, and bytecode buffers. `printf_debug` is gated by global `filter_parser_debug`.
- Dependencies/integration/risks: depends on URCU lists and later stages (`ir_op`, bytecode allocs). This is the shared contract between parser, IR generation, XML printer, validation passes, and bytecode generation. Study the `expression` chaining fields carefully: `prev`, `next`, and `next_bracket` encode dotted/indexed field access and are central to later lowering.

## `sources/lttng-tools/src/common/filter/filter-ir.hpp`
- Purpose: defines the filter intermediate representation used after AST lowering and before bytecode emission.
- Important symbols/config: `ir_data_type`, `ir_op_type`, `ir_side`, `ir_load_string_type`, `ir_load_expression_type`, plus `ir_op` and its `root/load/unary/binary/logical` variants. String helpers `ir_data_type_str`, `ir_op_type_str`, and `ir_load_expression_type_str` abort on unknown values.
- Dependencies/integration/risks: imports AST enums for operator kinds. `IR_DATA_EXPRESSION` plus `ir_load_expression_op` model field/context lookups step-by-step, which the bytecode visitor later serializes. `IR_DATA_FIELD_REF` and `IR_DATA_GET_CONTEXT_REF` are defined here but not visibly constructed in this subset, suggesting either legacy/unused paths or generation elsewhere.

## `sources/lttng-tools/src/common/filter/filter-symbols.hpp`
- Purpose: prefixes flex/bison-generated lexer/parser symbols with `lttng_filter_...` names to avoid symbol collisions.
- Important symbols/config: a large macro remap set for scanner lifecycle, buffer switching, allocation, getters/setters, and `yylex_init`.
- Dependencies/integration/risks: intended for generated parser/lexer compilation units. Ordering matters with generated code includes; misuse would silently rename the wrong API surface.

## `sources/lttng-tools/src/common/filter/filter-visitor-generate-bytecode.cpp`
- Purpose: postorder-walks IR and emits runtime filter bytecode plus relocation data.
- Important symbols/config: `recursive_visit_gen_bytecode`, `visit_node_load[_expression]`, `visit_node_unary`, `visit_node_binary`, `visit_node_logical`, and `filter_visitor_bytecode_generate`. Legacy expression lowering recognizes `$ctx.*`, `$app.*`, and payload field chains and emits relocations.
- Dependencies/integration/risks: depends on bytecode helpers from `common/bytecode/bytecode.hpp`, IR shape from `filter-ir.hpp`, and parser context ownership from `filter-ast.hpp`. Logical ops implement short-circuiting via a patched skip offset. Notable risk: bytecode emission supports arithmetic ops that IR generation in this subset explicitly rejects, so the backend is broader than the current frontend. Also, relocation offsets are truncated to `uint16_t`, guarded only by `LTTNG_FILTER_MAX_LEN`.

## `sources/lttng-tools/src/common/filter/filter-visitor-generate-ir.cpp`
- Purpose: lowers parsed AST into typed IR and enforces many semantic constraints during construction.
- Important symbols/config: `generate_ir_recursive`, `make_op_load_*`, `create_load_expression`, unary/binary constructors, `filter_visitor_ir_generate`, and `filter_ir_free`. `get_literal_string_type` classifies plain vs trailing-star vs full-star glob patterns.
- Dependencies/integration/risks: depends on parser-produced AST link structure and `strutils_*` helpers for glob classification. Integration role is pivotal: later validation and bytecode emission assume this IR shape. Important study note: binary arithmetic (`* / % + -`) is currently rejected with “not supported”, while comparisons, logical ops, bitwise ops, literals, nested expressions, and field/context references are accepted.

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-check-binary-comparator.cpp`
- Purpose: validates comparator legality over IR, mainly for string operands.
- Important symbols/config: `check_bin_comparator` recursively walks IR and only permits `==` / `!=` when either side is `IR_DATA_STRING`.
- Dependencies/integration/risks: runs after IR generation through `filter_visitor_ir_check_binary_comparator`. This is a semantic gate before bytecode generation. Risk is limited scope: it does not inspect non-string comparator semantics beyond what IR generation already screened.

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-check-binary-op-nesting.cpp`
- Purpose: nominally checks binary-op nesting depth in IR.
- Important symbols/config: `check_bin_op_nesting_recursive` traverses binary nodes with an incremented `nesting` parameter; public entrypoint is `filter_visitor_ir_check_binary_op_nesting`.
- Dependencies/integration/risks: intended to support backend register constraints mentioned elsewhere, but in this visible implementation `nesting` is never tested, so the pass currently only validates op tags and recursion structure. That looks like an incomplete or stubbed check.

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-normalize-glob-patterns.cpp`
- Purpose: canonicalizes globbing literal strings in IR.
- Important symbols/config: `normalize_glob_patterns` mutates `IR_DATA_STRING` loads whose type is `IR_LOAD_STRING_TYPE_GLOB_STAR_END` or `IR_LOAD_STRING_TYPE_GLOB_STAR` using `strutils_normalize_star_glob_pattern`.
- Dependencies/integration/risks: relies on string-type classification set during IR generation. This is a mutating cleanup pass before validation/bytecode emission; callers must assume string buffers are owned and writable.

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-validate-globbing.cpp`
- Purpose: enforces globbing-specific comparison rules on IR string literals.
- Important symbols/config: `validate_globbing` implements two rules: full-star glob patterns cannot be compared against another non-plain glob, and full-star globbing is only legal with `==` / `!=`.
- Dependencies/integration/risks: complements `normalize_glob_patterns` and string type classification from IR generation. Compatibility exception is visible: “star only at end” patterns are treated more leniently for backward compatibility.

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-validate-string.cpp`
- Purpose: validates escape usage inside string literals in IR.
- Important symbols/config: `parse_char` only accepts escaped `\\` and `\*`; bare `*` is treated as wildcard, all other escapes are rejected. `validate_string` walks the IR and checks `IR_DATA_STRING` payloads.
- Dependencies/integration/risks: this is a strict parser-side semantic pass for literal syntax. Study note: wildcard recognition happens here, but normalization/typing happened earlier; invalid escapes fail the pipeline even if later passes could otherwise ignore them.

## `sources/lttng-tools/src/common/filter/filter-visitor-xml.cpp`
- Purpose: pretty-prints the AST as XML for debugging/inspection.
- Important symbols/config: `recursive_visit_print`, `recursive_visit_print_expression`, and `filter_visitor_print_xml`. It renders node type/operator kind and recursively prints expression chains/brackets.
- Dependencies/integration/risks: depends only on AST structure and parser context. There appears to be a likely bug in bracket printing for identifiers: it iterates `iter_node = node->u.expression.next` instead of `next_bracket`, which can misrepresent chained identifiers as bracketed expressions.

## `sources/lttng-tools/src/common/filter/memstream.hpp`
- Purpose: provides `lttng_fmemopen`, using native `fmemopen` when available or a temporary-file fallback otherwise.
- Important symbols/config: `LTTNG_HAVE_FMEMOPEN` controls the path. Fallback only supports `"rb"` mode, writes the buffer into `/tmp/lttng-tmp-XXXXXX`, rewinds, and unlinks the temp file.
- Dependencies/integration/risks: used where parser code wants a `FILE*` over in-memory data. Risk: fallback has filesystem dependency and only read-mode support; callers assuming full `fmemopen` semantics will be wrong on non-supporting systems.

## `sources/lttng-tools/src/common/format.hpp`
- Purpose: centralizes `fmt`-based formatting utilities and project-specific formatters.
- Important symbols/config: `fmt::formatter` specializations for `std::type_info`, `nonstd::optional<T>`, and `std::chrono::nanoseconds`; wrappers `lttng::format()` and `lttng::print()` catch `fmt::format_error`.
- Dependencies/integration/risks: depends on vendored `fmt`, `optional`, and a malloc-aware unique wrapper for demangling. Integration role is cross-cutting utility code. Study note: formatting failures are converted to printable fallback strings instead of propagating exceptions.

## `sources/lttng-tools/src/common/fs-handle-internal.hpp`
- Purpose: defines the internal virtual-interface shape for filesystem handles.
- Important symbols/config: `fs_handle` stores callback pointers `get_fd`, `put_fd`, `unlink`, `close`; comments explain daemon-specific implementations and fd-tracker-aware behavior.
- Dependencies/integration/risks: this is the ABI between generic file helpers and daemon-specific handle implementations. Risks are classic vtable-style ones: null or mismatched callbacks would crash generic wrappers.

## `sources/lttng-tools/src/common/fs-handle.cpp`
- Purpose: implements generic operations on `fs_handle` plus read/write/seek/truncate helpers that borrow and release an underlying fd.
- Important symbols/config: `fs_handle_get_fd`, `fs_handle_put_fd`, `fs_handle_unlink`, `fs_handle_close`, and wrappers around `lttng_read`, `lttng_write`, `ftruncate`, `lseek`.
- Dependencies/integration/risks: depends on the callback contract from `fs-handle-internal.hpp`. Integration role is to let higher layers do I/O without knowing whether fds are permanent or tracker-managed. Study note: every I/O helper must pair `get_fd`/`put_fd`; direct raw-fd caching elsewhere would violate the abstraction.

## `sources/lttng-tools/src/common/fs-handle.hpp`
- Purpose: public API for `fs_handle` consumers.
- Important symbols/config: documents borrowing semantics for `get_fd`/`put_fd`, deferred unlink semantics, and close behavior. Declares small POSIX-like helper functions.
- Dependencies/integration/risks: higher-level code such as trace chunk and index file handling should use this instead of direct `open`/`close`. Important operational risk is holding borrowed fds too long, which the comments explicitly forbid when fd-tracking is active.

## `sources/lttng-tools/src/common/fs-utils.cpp`
- Purpose: detects whether a filesystem supports Linux `MADV_REMOVE`, memoizing the result per path or default shm filesystem.
- Important symbols/config: Linux-only helper `fd_supports_madv_remove`, public `lttng::utils::fs_supports_madv_remove(const char *shm_path) noexcept`, static caches guarded by `std::mutex`, and test filename `DEFAULT_MADV_REMOVE_TEST_FILENAME`.
- Dependencies/integration/risks: depends on directory-handle helpers, `shm_open`, `mmap`, `madvise`, and logging. Integration role is feature probing for storage strategies. Risk: cache can become stale across remounts, which the file documents explicitly.

## `sources/lttng-tools/src/common/fs-utils.hpp`
- Purpose: declares the MADV_REMOVE capability probe utility.
- Important symbols/config: single API `lttng::utils::fs_supports_madv_remove(const char *shm_path = nullptr) noexcept`.
- Dependencies/integration/risks: thin header; behavior is platform-dependent and always false on non-Linux in the visible implementation.

## `sources/lttng-tools/src/common/futex.cpp`
- Purpose: wraps URCU futex primitives for a specific N-wakers/1-waiter synchronization scheme.
- Important symbols/config: `futex_wait_update`, `futex_nto1_prepare`, `futex_nto1_wait`, `futex_nto1_wake`. Uses `uatomic_*`, memory barriers, and `futex_async`.
- Dependencies/integration/risks: relies on userspace RCU’s documented protocol. Integration role is low-level synchronization, likely around shared-memory/wait paths. Risk is protocol misuse: comments explicitly say the scheme only works for N-to-1.

## `sources/lttng-tools/src/common/futex.hpp`
- Purpose: declares the futex helper API.
- Important symbols/config: four function prototypes over `int32_t *`.
- Dependencies/integration/risks: tiny interface; semantics live in the `.cpp` comments and must be understood by callers.

## `sources/lttng-tools/src/common/hashtable/hashtable-symbols.hpp`
- Purpose: prefixes URCU lock-free hashtable symbols to avoid collisions.
- Important symbols/config: macro remaps for `cds_lfht_*` and related internals such as `_cds_lfht_new`.
- Dependencies/integration/risks: build-time symbol hygiene only; critical when bundling/linking against shared URCU-derived code.

## `sources/lttng-tools/src/common/hashtable/hashtable.cpp`
- Purpose: implements LTTng’s typed wrapper around URCU lock-free hash tables.
- Important symbols/config: `lttng_ht_new/destroy`, typed node init/free helpers, add/lookup/delete/count APIs, and type-specific match/hash dispatch based on `lttng_ht_type`. Global seed initialization is protected by `seed_lock`.
- Dependencies/integration/risks: depends heavily on URCU (`cds_lfht_*`, read-side guards) and hashing helpers in `utils.cpp`. Integration role is shared infrastructure for concurrent maps. Study note: lookup requires external RCU read lock per comment, while modification helpers take a read lock internally to protect against ABA.

## `sources/lttng-tools/src/common/hashtable/hashtable.hpp`
- Purpose: declares the typed hashtable wrapper API and node/container helpers.
- Important symbols/config: `lttng_ht`, `lttng_ht_iter`, typed node structs for string/ulong/u64/two-u64 keys, add/replace APIs, `lttng_ht_iter_get_node`, and `lttng_ht_node_container_of`.
- Dependencies/integration/risks: exposes RAII-friendly `uptr` and deleter, but lifetime of stored nodes remains caller-managed. The template helpers assume node layout inheritance stays stable.

## `sources/lttng-tools/src/common/hashtable/seed.cpp`
- Purpose: defines the exported global hashtable seed.
- Important symbols/config: `unsigned long lttng_ht_seed;`
- Dependencies/integration/risks: initialized lazily by `lttng_ht_new`. Very small but relevant for hashing consistency across the process.

## `sources/lttng-tools/src/common/hashtable/utils.cpp`
- Purpose: implements key hashing and equality helpers, including embedded Bob Jenkins hash routines.
- Important symbols/config: `hash_key_ulong`, `hash_key_u64`, `hash_key_str`, `hash_key_two_u64`, plus matching helpers. Endianness/alignment-specialized `hashlittle` and `hashword2` are the core algorithms.
- Dependencies/integration/risks: used by hashtable wrapper code. The code is performance-oriented and contains alignment/valgrind branches; it is not cryptographic. Study note: `hash_key_ulong` treats the numeric value itself as the key, not the address.

## `sources/lttng-tools/src/common/hashtable/utils.hpp`
- Purpose: declares hashing and key-comparison helpers for the hashtable layer.
- Important symbols/config: prototypes for ulong/u64/string/two-u64 hash and match functions.
- Dependencies/integration/risks: straightforward interface; semantics depend on callers passing the right key representation.

## `sources/lttng-tools/src/common/health/health.cpp`
- Purpose: implements daemon/app thread liveness monitoring using per-thread TLS state plus a global registry.
- Important symbols/config: `health_app`, TLS `thread_local health_state`, `health_app_create/destroy`, `health_check_state`, `health_register`, `health_unregister`, and internal time-delta validation logic.
- Dependencies/integration/risks: depends on list management, atomics, and external defaults/clock helpers. Integration role is watchdog infrastructure. Risk: `time_diff()` appears to compute nanosecond borrow incorrectly (`tv_sec` used where `tv_nsec` is expected), which could skew timeout checks.

## `sources/lttng-tools/src/common/index/ctf-index.hpp`
- Purpose: defines the on-disk CTF packet index header/record layout and version mapping helpers.
- Important symbols/config: `CTF_INDEX_MAGIC`, version constants, packed structs `ctf_packet_index_file_hdr` and `ctf_packet_index`, `ctf_packet_index_len`, `lttng_to_index_major/minor`, and header initializer.
- Dependencies/integration/risks: endian conversion is explicit: all fields are stored big-endian. Integration role is ABI-sensitive trace/index file format. Study note: minor version 0 omits later fields after `stream_id`; version-specific length calculation is central for compatibility.

## `sources/lttng-tools/src/common/index/index.cpp`
- Purpose: creates, opens, reads, writes, and refs index files backed by trace chunks and `fs_handle`.
- Important symbols/config: `_lttng_index_file_create_from_trace_chunk`, read-only/write constructors, `lttng_index_file_write/read/get/put`, and `lttng_index_file_release`. Creation optionally unlinks an existing file to preserve live-reader semantics during rotation.
- Dependencies/integration/risks: depends on trace chunk APIs, file-handle abstraction, and CTF index layout. Integration role is persistent packet indexing for trace streams. Study note: write mode initializes and writes a header immediately; read mode validates magic/version/record length before accepting the file.

## `sources/lttng-tools/src/common/index/index.hpp`
- Purpose: declares the index-file object and lifecycle/read-write API.
- Important symbols/config: `lttng_index_file` stores fs handle, version, element length, owning trace chunk, and URCU refcount.
- Dependencies/integration/risks: higher-level consumer/trace code uses this to manage index sidecar files. The refcount contract is explicit and important because files are tied to trace chunk lifetime.

## `sources/lttng-tools/src/common/ini-config/ini-config.cpp`
- Purpose: provides higher-level daemon config loading over the generic INI parser.
- Important symbols/config: exported boolean strings (`yes/true/on/no/false/off`), `config_get_section_entries`, `config_parse_value`, and internal section filter callback.
- Dependencies/integration/risks: reads system config, then user-home config, then optional override path, invoking a user callback for matching entries. `config_parse_value` accepts unsigned integers or booleans only; because it returns `int`, very large `strtoul` values may truncate.

## `sources/lttng-tools/src/common/ini-config/ini-config.hpp`
- Purpose: declares the config entry abstraction, callback type, section reader, and value parser.
- Important symbols/config: `config_entry`, `config_entry_handler_cb`, `config_get_section_entries`, `config_parse_value`.
- Dependencies/integration/risks: documents callback lifetime rules and path precedence. Positive return values from `config_get_section_entries` mean parser line numbers, not success codes.

## `sources/lttng-tools/src/common/ini-config/ini.cpp`
- Purpose: vendored `inih` parser implementation adapted to project conventions.
- Important symbols/config: helpers `rstrip`, `lskip`, `find_char_or_comment`, `strncpy0`; public `ini_parse_file` and `ini_parse`. Supports BOMs and multiline values via compile-time macros.
- Dependencies/integration/risks: this is generic parsing infrastructure used by `ini-config.cpp`. Study note: comments beginning with `;` are always supported, while `#` is only treated as a comment at line start.

## `sources/lttng-tools/src/common/ini-config/ini.hpp`
- Purpose: public header for the vendored INI parser.
- Important symbols/config: callback type `ini_entry_handler`, parse APIs, and configurable macros `INI_ALLOW_MULTILINE`, `INI_ALLOW_BOM`, `INI_USE_STACK`, `INI_MAX_LINE`.
- Dependencies/integration/risks: behavior can change at compile time through those macros; callers need to respect handler lifetime semantics.

## `sources/lttng-tools/src/common/io-hint.cpp`
- Purpose: provides advisory flush/page-cache hint utilities over file ranges with platform fallbacks.
- Important symbols/config: `flush_range_sync/async`, fallback `mmap`+`msync` implementation when `sync_file_range` is absent, optional `posix_fadvise(POSIX_FADV_DONTNEED)`, and public `lttng::io::hint_*` APIs.
- Dependencies/integration/risks: depends on kernel/file APIs and scope-exit cleanup. Integration role is I/O tuning rather than correctness. Risk: mmap-based fallback requires mapping the exact range and may be more expensive or constrained than native `sync_file_range`.

## `sources/lttng-tools/src/common/io-hint.hpp`
- Purpose: declares the I/O hint APIs.
- Important symbols/config: synchronous flush, async flush, and flush-plus-dont-need helpers under `lttng::io`.
- Dependencies/integration/risks: simple interface; semantics are advisory and platform-dependent.

## `sources/lttng-tools/src/common/kernel-consumer/kernel-consumer.cpp`
- Purpose: implements the kernel-side consumer daemon logic: snapshotting, metadata handling, stream setup, subbuffer extraction, and command processing from sessiond.
- Important symbols/config: snapshot helpers (`lttng_kconsumer_take_snapshot`, `*_get_*_snapshot`), `lttng_kconsumer_recv_cmd`, metadata sync, subbuffer extraction helpers, `lttng_kconsumer_set_stream_ops`, and `lttng_kconsumer_on_recv_stream`. Command handling covers channel/stream add, relayd setup, snapshots, rotation, clear, trace chunk lifecycle, and packet opening.
- Dependencies/integration/risks: deeply integrated with kernel control ioctls, generic consumer infrastructure, trace chunks, relayd, health reporting, live mode, and index/metadata handling. Key study areas are output mode split (`MMAP` vs splice), metadata coherency support probing, and snapshot fallback behavior for older kernels. Risks are concurrency-heavy: many code paths assume specific lock/RCU ordering, and older kernel feature fallbacks deliberately weaken behavior.

## `sources/lttng-tools/src/common/kernel-consumer/kernel-consumer.hpp`
- Purpose: public interface for kernel consumer operations.
- Important symbols/config: exported snapshot, command receive, stream receive, data-pending, and metadata sync functions; `KERNEL_CTF_SPEC_MAJOR/MINOR` advertise tracer format expectations.
- Dependencies/integration/risks: thin declaration layer for the implementation above; the ABI/version constants matter when interfacing with kernel tracer output.

## `sources/lttng-tools/src/common/kernel-ctl/kernel-ctl.cpp`
- Purpose: wraps LTTng kernel tracer ioctls behind typed helper functions and handles compatibility between old and new kernel ABIs.
- Important symbols/config: `LTTNG_IOCTL_CHECK`, `LTTNG_IOCTL_NO_CHECK`, lazy global `lttng_kernel_abi_use_old_abi`, `compat_ioctl_no_arg`, and a large family of `kernctl_*` helpers for sessions, channels, events, filters, trackers, counters, ring buffers, and metadata.
- Dependencies/integration/risks: sits directly atop `ioctl` numbers from `kernel-ioctl.hpp` and ABI structs from kernel headers. Integration role is the sole user-space/kernel boundary wrapper in this subset. Study note: compatibility decisions are stateful and process-global; once old/new ABI is inferred, later calls follow that branch.

## `sources/lttng-tools/src/common/kernel-ctl/kernel-ctl.hpp`
- Purpose: declares the kernel control wrapper API used by the rest of the daemon/consumer stack.
- Important symbols/config: prototypes span session lifecycle, event creation, tracker control, filter/capture upload, ring-buffer operations, snapshots, metadata, and index field extraction.
- Dependencies/integration/risks: callers rely on this typed façade rather than raw ioctls. The header also documents syscall-mask allocation semantics.

## `sources/lttng-tools/src/common/kernel-ctl/kernel-ioctl.hpp`
- Purpose: defines the numeric ioctl ABI shared with the kernel tracer, including old and current variants.
- Important symbols/config: kernel ABI version macros, ring-buffer ioctl numbers, session/channel/event/tracker/counter/event-notifier ioctls, and intentionally preserved “wrong direction” legacy ioctls for compatibility.
- Dependencies/integration/risks: this is ABI-critical binary tooling material. Study note: the file itself documents duplicated numbers and backward-compat quirks; any change here is compatibility-sensitive across kernel and userspace.
