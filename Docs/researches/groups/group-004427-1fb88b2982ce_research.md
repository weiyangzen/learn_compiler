## `sources/bpf-next/tools/lib/bpf/libbpf.h`
- Purpose: primary public libbpf API header for opening, preparing, loading, attaching, pinning, querying, and linking eBPF objects, programs, maps, links, ring/perf buffers, and skeletons.
- Important symbols/configuration: `libbpf_major_version()`, `libbpf_minor_version()`, `libbpf_version_string()`, `enum libbpf_errno`, `libbpf_set_print()`, `struct bpf_object_open_opts`, many `*_opts` structs with `sz` plus `type__last_field` compatibility markers, and broad object/program/map/link accessors and attach APIs.
- Dependencies: relies on Linux UAPI types from `<linux/bpf.h>`, common macros from `libbpf_common.h`, and legacy compatibility declarations from `libbpf_legacy.h`.
- Integration role: defines the stable surface that the rest of this directory implements; many internal helpers in other files are there to satisfy these declarations and preserve ABI/behavior.
- Risks: this API is heavily stateful. Many setters only work before object load; instruction streams can change between open/prepare/load; options structs require correct `.sz`; some APIs are explicitly thread-safe (`libbpf_set_print()`), while global registration APIs elsewhere are not.
- Study notes: the file shows libbpf’s compatibility pattern clearly: opaque structs, forward/backward-compatible options structs, “auto” behaviors (`autoload`, `autoattach`, implicit token creation), and public APIs grouped around object lifecycle, attachment families, runtime buffers, probing, skeletons, generated loaders, and static linking.

## `sources/bpf-next/tools/lib/bpf/libbpf.map`
- Purpose: ELF symbol version script controlling which libbpf symbols are exported and in which ABI version they first appeared.
- Important symbols/configuration: version nodes from `LIBBPF_0.0.1` through `LIBBPF_1.8.0`; `global:` lists exported APIs; `local: *;` hides everything else.
- Dependencies: tied directly to the public declarations in `libbpf.h`/`libbpf_legacy.h` and to symbol-versioning support in internal build logic.
- Integration role: this is the ABI contract for shared-library consumers. It preserves old symbol versions while allowing new APIs to be added incrementally.
- Risks: header declarations and version script must stay aligned. Missing exports, wrong version placement, or accidental exposure of internal symbols would break consumers or compatibility promises.
- Study notes: useful for dating APIs. For example, `bpf_program__clone` appears in `LIBBPF_1.8.0`, `bpf_object__prepare` in `LIBBPF_1.6.0`, and many legacy getters remain exported for compatibility.

## `sources/bpf-next/tools/lib/bpf/libbpf_common.h`
- Purpose: shared user-facing helper macros for symbol visibility, deprecation, version gating, overload emulation, and options-struct initialization/reset.
- Important symbols/configuration: `LIBBPF_API`, `LIBBPF_DEPRECATED`, `LIBBPF_DEPRECATED_SINCE`, `__LIBBPF_CURRENT_VERSION_GEQ`, overload helpers like `___libbpf_overload`, and `LIBBPF_OPTS` / `LIBBPF_OPTS_RESET`.
- Dependencies: includes `libbpf_version.h` for compile-time version gating and `<string.h>` for `memset`/`memcpy`.
- Integration role: standardizes how public options structs are safely initialized and how deprecations are activated relative to the current libbpf version.
- Risks: macro-heavy; depends on callers following the `.sz` convention. The comments note padding-byte initialization is best-effort, not formally guaranteed by C.
- Study notes: `LIBBPF_OPTS` is central to most call sites in the C files here; it zeroes structs, sets `.sz`, and supports designated initializers without forcing callers to manually maintain future-compatible sizing.

## `sources/bpf-next/tools/lib/bpf/libbpf_internal.h`
- Purpose: internal-only backbone header for logging, compatibility shims, option validation, feature probing, BTF/BTF.ext handling, FD/syscall helpers, and ELF/BTF utility declarations.
- Important symbols/configuration: poison pragmas against kernel-only typedefs and `reallocarray`, symbol-versioning macros (`DEFAULT_VERSION`, `COMPAT_VERSION`), logging macros (`pr_warn`, `pr_info`, `pr_debug`), `struct bpf_link`, `libbpf_reallocarray`, `libbpf_validate_opts`, `OPTS_*` helpers, `enum kern_feature_id`, `struct kern_feature_cache`, BTF.ext structs/iterators, and error adapters (`libbpf_err*`).
- Dependencies: uses libelf, Linux headers, `relo_core.h`, `libbpf.h`, and `btf.h`.
- Integration role: this is the internal contract used by implementation files; it centralizes repeated patterns like ABI-safe option parsing, endian swapping, FD hygiene, feature caches, and BTF section traversal.
- Risks: many helpers encode subtle invariants. `OPTS_VALID` rejects non-zero unknown bytes; endian helpers assume correct section typing; FD helpers close/dup descriptors; internal APIs are not stable for external users.
- Study notes: especially important for understanding how libbpf preserves forward compatibility (`sz` validation), how shared/static symbol versioning differs, and how BTF/BTF.ext records are traversed and rewritten.

## `sources/bpf-next/tools/lib/bpf/libbpf_legacy.h`
- Purpose: compatibility header for discouraged or deprecated libbpf APIs retained for older applications.
- Important symbols/configuration: `enum libbpf_strict_mode`, `libbpf_set_strict_mode()`, `libbpf_get_error()`, `DECLARE_LIBBPF_OPTS`, and legacy getter wrappers like `bpf_program__get_type()` and `bpf_map__get_pin_path()`.
- Dependencies: Linux BPF UAPI plus `libbpf_common.h`.
- Integration role: keeps pre-1.0 migration code building and running, even though comments say strict mode no longer has effect as of libbpf 1.0+.
- Risks: semantics are intentionally reduced. `libbpf_get_error()` is explicitly discouraged because it now just reflects `errno` for `NULL` returns and can be wrong if `errno` changed.
- Study notes: the comments are the key content here; they document the behavioral transition from older ERR_PTR-style APIs and pre-1.0 strictness flags to the newer NULL+`errno` model.

## `sources/bpf-next/tools/lib/bpf/libbpf_probes.c`
- Purpose: implements runtime feature probing for program types, map types, helpers, kernel version quirks, and raw BTF loading.
- Important symbols/configuration: `get_kernel_version()` with Ubuntu/Debian-specific parsing, `probe_prog_load()`, `libbpf_probe_bpf_prog_type()`, `libbpf_probe_bpf_map_type()`, `libbpf_probe_bpf_helper()`, `libbpf__load_raw_btf*()`, and `load_local_storage_btf()`.
- Dependencies: public `bpf.h` syscall wrappers, `libbpf_internal.h`, Linux BTF/filter/version headers, `uname`, `/proc/version_signature`, and distro-specific kernel version formats.
- Integration role: backs the public probe APIs in `libbpf.h`; it also supports internal feature detection workflows that need minimal synthetic programs/maps/BTF payloads.
- Risks: probing is heuristic and verifier-message-dependent in places. Helper support detection parses verifier strings; some program types are intentionally unsupported for probing; distro kernel version parsing is format-sensitive.
- Study notes: this file shows libbpf’s pragmatic strategy: build the smallest valid object for each feature, load/create it, and interpret success or specific expected failures as support signals.

## `sources/bpf-next/tools/lib/bpf/libbpf_utils.c`
- Purpose: implements user-facing error string handling plus an internal SHA-256 routine.
- Important symbols/configuration: `libbpf_strerror()`, thread-local `libbpf_errstr()`, internal error-string table keyed by `enum libbpf_errno`, and `libbpf_sha256()` with local block-processing helpers/macros.
- Dependencies: `libbpf.h`, `libbpf_internal.h`, libc string/stdio/errno, Linux byte-order helpers.
- Integration role: provides readable diagnostics for both standard `errno` values and libbpf-specific error codes; SHA-256 is reusable internal tooling for features like content hashing.
- Risks: `libbpf_errstr()` returns a thread-local buffer for unknown codes; callers must copy if needed long-term. `libbpf_strerror()` can return `-ERANGE` if output buffers are too small.
- Study notes: the SHA-256 code is fully self-contained and endian-aware via explicit BE load/store helpers, which matters for portability and binary-tooling correctness.

## `sources/bpf-next/tools/lib/bpf/libbpf_version.h`
- Purpose: compile-time version constants for libbpf.
- Important symbols/configuration: `LIBBPF_MAJOR_VERSION 1`, `LIBBPF_MINOR_VERSION 8`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: feeds public version APIs/macros and gates deprecation logic in `libbpf_common.h`.
- Risks: changing these values affects deprecation macro expansion and version-reporting behavior across the library.
- Study notes: current headers are aligned to libbpf 1.8 in this subset.

## `sources/bpf-next/tools/lib/bpf/linker.c`
- Purpose: implements libbpf’s static BPF object linker, merging multiple relocatable BPF ELF objects into one final ELF with consolidated sections, symbols, relocations, `.BTF`, and `.BTF.ext`.
- Important symbols/configuration: core structs `src_sec`, `src_obj`, `glob_sym`, `dst_sec`, `bpf_linker`; public APIs `bpf_linker__new*`, `bpf_linker__add_*`, `bpf_linker__finalize`, `bpf_linker__free`; many sanity-check and append/finalize helpers.
- Dependencies: libelf, `btf.h`, `strset.h`, `libbpf_internal.h`, Linux BTF and ELF definitions, memfd/syscalls.
- Integration role: backs the public linker APIs declared in `libbpf.h`; it is responsible for ABI-relevant object-file rewriting, symbol resolution, and BTF/BTF.ext reconstruction.
- Risks: this code is highly invariant-driven. It rejects incompatible section metadata, conflicting strong globals, malformed relocations/BTF, mixed endianness, and mismatched `.BTF.ext` record sizes. Extern/global resolution depends on precise BTF matching, including special handling for `.maps` definitions.
- Study notes: the most important concepts are section dedup/extension, symbol remapping (`sym_map`), BTF type remapping (`btf_type_map`), extern resolution via BTF rather than just ELF symbols, and final BTF dedup before emitting output sections.

## `sources/bpf-next/tools/lib/bpf/netlink.c`
- Purpose: netlink-based implementations for XDP link management/querying and TC qdisc/filter management.
- Important symbols/configuration: netlink open/send/receive helpers, `bpf_xdp_attach()`, `bpf_xdp_detach()`, `bpf_xdp_query()`, `bpf_xdp_query_id()`, `bpf_tc_hook_create()`, `bpf_tc_hook_destroy()`, `bpf_tc_attach()`, `bpf_tc_detach()`, `bpf_tc_query()`, plus internal metadata structs for XDP state.
- Dependencies: netlink sockets, rtnetlink/generic-netlink, `nlattr.h` request/attribute builders, Linux `if_link`/`pkt_cls`/`netdev` interfaces, public `bpf.h` info queries.
- Integration role: this is the userspace plumbing behind the public XDP/TC APIs from `libbpf.h`, translating option structs into netlink messages and parsing kernel replies.
- Risks: message parsing is sensitive to sequence/pid correctness and kernel attribute layouts. Feature queries for `netdev` generic netlink gracefully degrade when the family is absent. TC APIs enforce many argument combinations and reject unsupported attach modes.
- Study notes: the library uses the same `OPTS_VALID/GET/SET` pattern here as elsewhere. Netlink extended ACK parsing is integrated for better diagnostics, and XDP querying splits route-netlink attachment info from generic-netlink feature info.

## `sources/bpf-next/tools/lib/bpf/nlattr.c`
- Purpose: low-level netlink attribute parsing, validation, and extended-ACK error extraction.
- Important symbols/configuration: attribute min-length table, `libbpf_nla_parse()`, `libbpf_nla_parse_nested()`, `validate_nla()`, and `libbpf_nla_dump_errormsg()`.
- Dependencies: Linux rtnetlink/netlink layout, `nlattr.h`, and internal logging.
- Integration role: shared parser used by `netlink.c` to decode kernel replies safely and consistently.
- Risks: duplicate attributes overwrite earlier ones with only a warning; validation is policy-driven, so missing or weak policies can accept malformed payloads. Extended ACK dumping depends on `NLM_F_ACK_TLVS`.
- Study notes: this file is intentionally small but central; most higher-level netlink logic depends on its attribute indexing and minimal type/length validation.

## `sources/bpf-next/tools/lib/bpf/nlattr.h`
- Purpose: declarations and inline helpers for constructing and parsing netlink attributes/messages.
- Important symbols/configuration: `enum` libbpf NLA types, `struct libbpf_nla_policy`, `struct libbpf_nla_req`, iterator macro `libbpf_nla_for_each_attr`, accessor helpers like `libbpf_nla_getattr_u32()`, and builders `nlattr_add()`, `nlattr_begin_nested()`, `nlattr_end_nested()`.
- Dependencies: Linux netlink/rtnetlink/genetlink headers and libc string/errno.
- Integration role: provides the compact request buffer format and helper API used throughout `netlink.c`.
- Risks: `struct libbpf_nla_req` has a fixed 128-byte payload buffer, so larger composed messages fail with `-EMSGSIZE`. The accessors assume correct type/length validation happened earlier.
- Study notes: this header exposes the exact message-building model used here: a stack-allocated request object with incremental aligned attribute appends and explicit nested-attribute framing.
